# Deployment

## Docker

### Build the image

```bash
make docker-build
# equivalent: docker build -t colombo:local .
```

The `Dockerfile` uses a two-stage build:

1. **Builder** — `maven:3.9.11-eclipse-temurin-21`: compiles and packages the JAR.
2. **Runtime** — `eclipse-temurin:21-jre-alpine`: copies only the JAR, keeping the image small.

The container exposes the HTTP/actuator port, the FTP control port, and the passive data port range — all driven by build args (see below).

### Run the image

```bash
make docker-run
# equivalent: docker run --rm -p 8080:8080 --env-file .env colombo:local
```

For production, pass all three port variables. The `-p` flags must match the env var values:

```bash
docker run --rm \
  -p 8080:8080 \
  -p 21:21 \
  -p 65000-65100:65000-65100 \
  -e PORT=8080 \
  -e COLOMBO_FTP_PORT=21 \
  -e COLOMBO_FTP_PASSIVE_PORTS=65000-65100 \
  --env-file .env \
  colombo:latest
```

### Manage tenants from inside the container

The runtime image now includes a built-in `tenants-cli` command (plus `psql`), so you can manage tenants directly from the container shell without `make`.

```bash
# open an interactive shell in a running container
docker exec -it colombo-backend bash

# run tenant manager
tenants-cli
```

Or run it directly in one step:

```bash
docker exec -it colombo-backend tenants-cli
```

`tenants-cli` uses `DATABASE_URL`, `DATABASE_USER`/`DB_USERNAME`, and `DATABASE_PASSWORD` from environment variables already set on the container.

To also align the image's `EXPOSE` metadata, pass the same values as build args:

```bash
docker build \
  --build-arg PORT=8080 \
  --build-arg COLOMBO_FTP_PORT=21 \
  --build-arg COLOMBO_FTP_PASSIVE_PORTS=65000-65100 \
  -t colombo:latest .
```

> **Passive ports:** Set `COLOMBO_FTP_PASSIVE_PORTS` to the smallest range that covers your expected concurrency — one port per concurrent upload. On a home router, forward only the ports in that range.

### Health check

The Dockerfile includes a built-in health check:

```
HEALTHCHECK --interval=30s --timeout=5s --start-period=40s --retries=3 \
  CMD wget -qO- "http://127.0.0.1:${PORT:-8080}/actuator/health" || exit 1
```

## GitHub Actions CI/CD

Workflow file: `.github/workflows/backend-deploy.yml`

### Required Repository Secrets

| Secret              | Description                                                 |
| ------------------- | ----------------------------------------------------------- |
| `DEPLOYMENT_TOKEN`  | GHCR token with `packages:write` and `packages:read` scopes |
| `DEPLOY_HOST`       | SSH hostname of the deployment target                       |
| `DEPLOY_USER`       | SSH username                                                |
| `DEPLOY_SSH_KEY`    | Private SSH key for deployment access                       |
| `DATABASE_URL`      | Production JDBC connection URL                              |
| `DATABASE_USER`     | Production database username                                |
| `DATABASE_PASSWORD` | Production database password                                |
| `COLOMBO_METRICS_TOKEN` | Random dedicated bearer token of at least 16 characters for Prometheus scrapes |

### Required Repository Variables

| Variable                               | Recommended Value | Description                                                                                                                       |
| -------------------------------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `HTTP_PORT`                            | `8080`            | Host port for the HTTP / actuator server                                                                                          |
| `COLOMBO_FTP_PORT`                     | `21`              | FTP control channel port                                                                                                          |
| `COLOMBO_FTP_PASSIVE_PORTS`            | `65000-65100`     | FTP passive data port range (narrow to reduce forwarded ports)                                                                    |
| `COLOMBO_FTP_PASSIVE_EXTERNAL_ADDRESS` | _(optional)_      | Public IP or hostname advertised in `PASV` replies. If unset, deploy falls back to `DEPLOY_HOST` and resolves IPv4 at deploy time |
| `JPA_DDL_AUTO`                         | `validate`        | Hibernate schema validation mode                                                                                                  |
| `FLYWAY_ENABLED`                       | `true`            | Run Flyway migrations on startup                                                                                                  |
| `FLYWAY_BASELINE_ON_MIGRATE`           | `true`            | Required when first applying Flyway to an existing schema                                                                         |

### Pipeline Summary

1. Build and test the JAR.
2. Build and push the Docker image to GHCR.
3. SSH into `DEPLOY_HOST` and pull + restart the container.

Pull requests additionally start the packaged application against PostgreSQL,
verify anonymous metrics access returns `401`, perform an authenticated scrape,
assert the required service/domain families and privacy boundary, and validate
the exposition with `promtool check metrics`.

## Prometheus scrape

Configure Prometheus with the same dedicated token stored in
`COLOMBO_METRICS_TOKEN`:

```yaml
scrape_configs:
  - job_name: colombo
    metrics_path: /actuator/prometheus
    authorization:
      type: Bearer
      credentials: replace-with-secret
    static_configs:
      - targets: ['colombo.example.com:8080']
```

The endpoint must remain private at the network edge as well as token-protected.
The token is runtime-only; it is never baked into the image. The image embeds
the Git SHA as `COLOMBO_BUILD_VERSION` for `colombo_build_identity`.

### Runtime networking mode

The deployment workflow uses explicit Docker port mappings (`-p`) driven by repository variables:

- `${HTTP_PORT}:${HTTP_PORT}`
- `${COLOMBO_FTP_PORT}:${COLOMBO_FTP_PORT}`
- `${COLOMBO_FTP_PASSIVE_PORTS}:${COLOMBO_FTP_PASSIVE_PORTS}`

This keeps container networking isolated while still exposing FTP control + passive ranges.

> Important: because FTP passive mode advertises an external endpoint, deployment must still provide a valid public IPv4 (or resolvable hostname) via `COLOMBO_FTP_PASSIVE_EXTERNAL_ADDRESS` or `DEPLOY_HOST`.

## FTP Passive Mode: Known-good production setup

Use separate, explicit TCP forwarding rules on the router:

1. `WAN 21xx` control port (for example `2121`) -> `host:21xx`
2. `WAN passive-range` (for example `65000-65100`) -> `host:65000-65100`

Do **not** combine control + passive ports into a single multi-port forwarding rule on routers that apply FTP helpers/ALG, as this can cause passive ports to behave like control-channel traffic.

Also disable FTP protocol helpers when available:

- FTP ALG / FTP helper / protocol inspection.

## Production Checklist

- [ ] `COLOMBO_FTP_PORT` set (default `21`) and that port open inbound / forwarded.
- [ ] `COLOMBO_FTP_PASSIVE_PORTS` set to the minimum range needed and those ports open inbound / forwarded on router.
- [ ] Router has separate forwarding rules for control vs passive range (no combined multi-port FTP rule).
- [ ] FTP ALG/helper/protocol-inspection disabled on router/firewall.
- [ ] `COLOMBO_FTP_PASSIVE_EXTERNAL_ADDRESS` is set **or** `DEPLOY_HOST` resolves to current public IPv4.
- [ ] HTTP port (8080 or custom) accessible for health checks.
- [ ] `COLOMBO_MASTER_PASSWORD` set to a strong random value and stored as a secret.
- [ ] `COLOMBO_METRICS_TOKEN` set to an independent random value of at least 16 characters and stored as a secret.
- [ ] Anonymous `/actuator/prometheus` returns `401` and an authenticated scrape passes `promtool check metrics`.
- [ ] `JPA_DDL_AUTO=validate` (never `create` or `drop` in production).
- [ ] `FLYWAY_ENABLED=true`.
- [ ] PostgreSQL using a dedicated user with minimal privileges (no superuser).
- [ ] CMS endpoints use HTTPS.
- [ ] Tenant API keys rotated periodically (see [Tenant Management](Tenant-Management#rotate-api-key)).

## Troubleshooting cheatsheet (passive mode)

Symptoms indicating passive-port misrouting:

- uploads/listings hang after `PASV`,
- server logs show data accept timeouts,
- probing a passive port from WAN returns FTP control banner (`220 Service ready for new user`).

Quick validation:

1. Probe a passive port from WAN (for example `:60021`).
2. If that port behaves like FTP control (`220`/`530`) outside an active transfer, forwarding/helper behavior is wrong.
3. Re-check separate router rules and disable FTP ALG/helper.
