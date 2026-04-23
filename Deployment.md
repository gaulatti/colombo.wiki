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
  -p 60000-60004:60000-60004 \
  -e PORT=8080 \
  -e COLOMBO_FTP_PORT=21 \
  -e COLOMBO_FTP_PASSIVE_PORTS=60000-60004 \
  --env-file .env \
  colombo:latest
```

To also align the image's `EXPOSE` metadata, pass the same values as build args:

```bash
docker build \
  --build-arg PORT=8080 \
  --build-arg COLOMBO_FTP_PORT=21 \
  --build-arg COLOMBO_FTP_PASSIVE_PORTS=60000-60004 \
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

| Secret | Description |
|---|---|
| `DEPLOYMENT_TOKEN` | GHCR token with `packages:write` and `packages:read` scopes |
| `DEPLOY_HOST` | SSH hostname of the deployment target |
| `DEPLOY_USER` | SSH username |
| `DEPLOY_SSH_KEY` | Private SSH key for deployment access |
| `DATABASE_URL` | Production JDBC connection URL |
| `DATABASE_USER` | Production database username |
| `DATABASE_PASSWORD` | Production database password |

### Required Repository Variables

| Variable | Recommended Value | Description |
|---|---|---|
| `HTTP_PORT` | `8080` | Host port for the HTTP / actuator server |
| `COLOMBO_FTP_PORT` | `21` | FTP control channel port |
| `COLOMBO_FTP_PASSIVE_PORTS` | `60000-60100` | FTP passive data port range (narrow to reduce forwarded ports) |
| `JPA_DDL_AUTO` | `validate` | Hibernate schema validation mode |
| `FLYWAY_ENABLED` | `true` | Run Flyway migrations on startup |
| `FLYWAY_BASELINE_ON_MIGRATE` | `true` | Required when first applying Flyway to an existing schema |

### Pipeline Summary

1. Build and test the JAR.
2. Build and push the Docker image to GHCR.
3. SSH into `DEPLOY_HOST` and pull + restart the container.

## Production Checklist

- [ ] `COLOMBO_FTP_PORT` set (default `21`) and that port open inbound / forwarded.
- [ ] `COLOMBO_FTP_PASSIVE_PORTS` set to the minimum range needed and those ports open inbound / forwarded on router.
- [ ] HTTP port (8080 or custom) accessible for health checks.
- [ ] `COLOMBO_MASTER_PASSWORD` set to a strong random value and stored as a secret.
- [ ] `JPA_DDL_AUTO=validate` (never `create` or `drop` in production).
- [ ] `FLYWAY_ENABLED=true`.
- [ ] PostgreSQL using a dedicated user with minimal privileges (no superuser).
- [ ] CMS endpoints use HTTPS.
- [ ] Tenant API keys rotated periodically (see [Tenant Management](Tenant-Management#rotate-api-key)).
