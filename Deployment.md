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

The multi-stage Dockerfile compiles a native Rust binary and runs it on Alpine with only CA certificates, `curl`, `bash`, and the PostgreSQL client. `tenants-cli` remains installed. PostgreSQL data and S3 objects are external; local FTP spool data is ephemeral container storage, matching v1.

## FTPS certificate

For `colombo.gaulatti.com`:

1. Issue a Let's Encrypt certificate on the host using DNS-01.
2. Renew it on the host with the same DNS provider integration.
3. Set repository variables `COLOMBO_FTPS_CERTIFICATE_PATH` and `COLOMBO_FTPS_PRIVATE_KEY_PATH` to the host's `fullchain.pem` and `privkey.pem` paths.
4. The deploy workflow verifies both files before replacing the container and mounts `/etc/letsencrypt` read-only.

If neither variable is set, Colombo deploys with ordinary FTP only. If only one is set or a file is absent, deployment fails before stopping the running container.

## GitHub Actions

`backend-ci.yml` requires formatting, strict Clippy, all tests, exactly 100% line and branch coverage, and the full Docker boundary on pull requests. It also assesses repository fit, requests a maintainer's second opinion when needed, and handles approval and auto-merge. See [CI and approval](CI-and-Approval).

`backend-deploy.yml` repeats source verification, builds/pushes `ghcr.io/<repository>:latest`, then deploys over the existing SSH path on `main`. After a bot merge, CI explicitly dispatches this workflow because `GITHUB_TOKEN` merges do not emit a new push workflow run.

Required existing secrets are `DEPLOYMENT_TOKEN`, `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, `DATABASE_URL`, `DATABASE_USER`, and `DATABASE_PASSWORD`. `COLOMBO_METRICS_TOKEN` is optional but recommended. Production variables remain `HTTP_PORT`, `COLOMBO_FTP_PORT`, `COLOMBO_FTP_PASSIVE_PORTS`, `COLOMBO_FTP_PASSIVE_EXTERNAL_ADDRESS`, and `FLYWAY_ENABLED`, plus the optional FTPS paths.

## Verification boundaries

Treat these separately:

1. source commit pushed;
2. Rust checks passed;
3. container built and pushed;
4. SSH deployment completed;
5. container health is `UP`;
6. public HTTP and external FTP/FTPS behavior works.

A green build alone is not production proof.
