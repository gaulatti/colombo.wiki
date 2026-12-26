# Deployment

Colombo runs continuously on premises as one container. Cloud Run is not a target because the FTP listener and passive data sockets must remain continuously reachable.

## Network

- Map `HTTP_PORT` to the same container port.
- Map `COLOMBO_FTP_PORT` to the same container port.
- Map the entire `COLOMBO_FTP_PASSIVE_PORTS` range one-to-one.
- Set `COLOMBO_FTP_PASSIVE_EXTERNAL_ADDRESS` to the public address; deployment falls back to and resolves `DEPLOY_HOST`.
- Keep router rules for the control and passive ranges separate, and disable FTP ALG/helper behavior when it interferes with passive connections.

One passive port is needed per simultaneous data transfer.

## Image and data

The multi-stage Dockerfile compiles a native Rust binary and runs it on Alpine with only CA certificates, `curl`, `bash`, and the PostgreSQL client. `tenants-cli` remains installed. PostgreSQL data and S3 objects are external.

Accepted bytes, durable receipts, retry state, and private operation context live in the spool directory selected by `COLOMBO_SPOOL_PATH`. The deploy workflow sets `COLOMBO_SPOOL_PATH=/var/lib/colombo/spool` and mounts the named Docker volume `colombo-spool` at that path, so the spool survives container replacement and host-service restarts. The volume is the durability boundary: without a persistent mount at the configured path, accepted operations are not guaranteed to survive container replacement. When `COLOMBO_SPOOL_PATH` is unset or blank, the application falls back to a spool directory under the system temporary directory, which carries no durability guarantee; a missing volume mount does not unset an explicitly configured path.

## FTPS certificate

FTPS is optional and off until configured. To turn it on with Let's Encrypt:

1. Issue a Let's Encrypt certificate on the host using DNS-01.
2. Renew it on the host with the same DNS provider integration.
3. Set repository variables `COLOMBO_FTPS_CERTIFICATE_PATH` and `COLOMBO_FTPS_PRIVATE_KEY_PATH` to the host's `fullchain.pem` and `privkey.pem` paths.
4. The deploy workflow verifies both files before replacing the container and mounts `/etc/letsencrypt` read-only.

If neither variable is set, Colombo deploys with ordinary FTP only. If only one is set or a file is absent, deployment fails before stopping the running container.

## GitHub Actions

`backend-ci.yml` requires formatting, strict Clippy, all tests, exactly 100% line and branch coverage, and the full Docker boundary on pull requests. It also assesses repository fit, requests a maintainer's second opinion when needed, and handles approval and auto-merge. See [CI and approval](CI-and-Approval).

`backend-deploy.yml` repeats source verification, builds one verified image, pushes source-SHA and `latest` tags, and passes the registry digest to the existing SSH deployment. Deployment pulls and runs `ghcr.io/<repository>@sha256:…`; it never uses `latest` as the deployment target. A missing or malformed digest fails before container replacement. The pulled image ID must exist, and the running container image ID must equal it; a mismatch stops the unverified replacement and fails the job. The workflow records the source SHA, registry digest, running image ID, and prior image ID. After a bot merge, check whether a deployment run exists for the merged SHA and explicitly dispatch the normal workflow if none exists; a successful merge alone does not prove deployment.

Required existing secrets are `DEPLOYMENT_TOKEN`, `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, `DATABASE_URL`, `DATABASE_USER`, and `DATABASE_PASSWORD`. `COLOMBO_METRICS_TOKEN` is optional but recommended. Production variables remain `HTTP_PORT`, `COLOMBO_FTP_PORT`, `COLOMBO_FTP_PASSIVE_PORTS`, `COLOMBO_FTP_PASSIVE_EXTERNAL_ADDRESS`, and `FLYWAY_ENABLED`, plus the optional FTPS paths.

The deploy job runs the container with `--restart=always` and passes `COLOMBO_BUILD_VERSION` as the deployed commit SHA. It stops and removes the previous `colombo-backend` container before starting the replacement, so a failed container start is not automatically rolled back.

## Verification boundaries

Treat these separately:

1. source commit pushed;
2. Rust checks passed;
3. container built and pushed;
4. SSH deployment completed;
5. container health is `UP`;
6. public HTTP and external FTP/FTPS behavior works.

A green build alone is not production proof. A successful deploy job shows only that the workflow step completed; it does not establish external service health, which image bytes are running, or terminal upload delivery.


## Verified immutable release and rollback — 2026-11-14

[PR #28](https://github.com/gaulatti/colombo/pull/28) was reviewed at
`43eb0d189a8740778fd86f1fd96ad101eda3ca43` and merged as
`8c500351bcfb6713b8297d4077df64545ab8034b`; their source trees match.
[Deployment run 43643817150](https://github.com/gaulatti/colombo/actions/runs/43643817150)
completed build, remote deployment and wiki publication successfully. Its receipt records:

- Registry image: `ghcr.io/gaulatti/colombo@sha256:a375bb51d6020938fa2e183cbe22d35d6243fcbc7999638ed2a263831adcf17f`.
- Verified running image ID: `sha256:e5734c7c8ba9c9b3c74a0768c3ed8f5a0a6ec7f47665ac4497872bd685804df0`.
- Prior running image ID: `sha256:30a779132f6e8999a6e3cd6de74280ac1c414baf1380c51bf275c27b98b8e158`.

The prior [verified release run 42165235751](https://github.com/gaulatti/colombo/actions/runs/42165235751)
exported that exact prior config/image ID and pushed registry digest
`sha256:11da8fca508dfa52f0130e5673e3ddc829e1b97e1f7616d0240776bc31d19b0f`
for source `53c19b43a883cf2ece34a9f43ebc212ed1931a1f`. These are distinct identities:
the registry manifest digest is not the Docker config/image ID. The correlation
is from the prior build/push log and the current deployment's captured prior ID;
a direct private-registry manifest read was not available on the agent machine.

If a release fails verification, an authorized deployment operator must restore
the recorded prior immutable registry image (or its still-retained exact local
image ID). Pull and inspect the prior image before stopping a healthy container;
require the expected config/image ID above. Recreate `colombo-backend` with the
same secret-owned configuration, port mappings, FTPS mounts, restart policy and
`colombo-spool` volume as the deployment workflow, setting the build-version
witness to the prior source SHA. Do not print container environment values or
replace the target with a mutable tag. Then require matching running image ID,
public HTTPS health and external FTP/FTPS verification. This is a documented
recovery procedure, not a tested rollback execution; no rollback was needed for
this successful release.

Fresh post-deployment probes returned `{"status":"UP"}` from
`https://colombo.gaulatti.com/actuator/health` and FTP control responses `220`
and `221` on `colombo.gaulatti.com:2121`. The configured backend HTTP port `3001`
is not directly reachable publicly; the verified external HTTP surface is HTTPS.
These probes establish service health, not authenticated upload delivery.
[Tenant smoke follow-up #29](https://github.com/gaulatti/colombo/issues/29) retains
licensed-fixture upload, truthful terminal receipt, checksum/CMS identity and
idempotent-retry acceptance, requiring its separately authorized tenant credential.
