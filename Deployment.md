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

The container exposes **port 8080** (HTTP/actuator). The FTP port must be mapped separately (see below).

### Run the image

```bash
make docker-run
# equivalent: docker run --rm -p 8080:8080 --env-file .env colombo:local
```

For production you also need to expose the FTP control port and passive data ports:

```bash
docker run --rm \
  -p 21:21 \
  -p 8080:8080 \
  -p 60000-60100:60000-60100 \
  --env-file .env \
  colombo:latest
```

> **Passive ports:** The server uses ports 60000–60100 for passive FTP data connections. All of these must be forwarded from the host and reachable from FTP clients.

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
| `HTTP_PORT` | `8080` | Host port for the HTTP server |
| `JPA_DDL_AUTO` | `validate` | Hibernate schema validation mode |
| `FLYWAY_ENABLED` | `true` | Run Flyway migrations on startup |
| `FLYWAY_BASELINE_ON_MIGRATE` | `true` | Required when first applying Flyway to an existing schema |

### Pipeline Summary

1. Build and test the JAR.
2. Build and push the Docker image to GHCR.
3. SSH into `DEPLOY_HOST` and pull + restart the container.

## Production Checklist

- [ ] FTP control port (21) open inbound.
- [ ] Passive ports 60000–60100 open inbound.
- [ ] HTTP port (8080 or custom) accessible for health checks.
- [ ] `COLOMBO_MASTER_PASSWORD` set to a strong random value and stored as a secret.
- [ ] `JPA_DDL_AUTO=validate` (never `create` or `drop` in production).
- [ ] `FLYWAY_ENABLED=true`.
- [ ] PostgreSQL using a dedicated user with minimal privileges (no superuser).
- [ ] CMS endpoints use HTTPS.
- [ ] Tenant API keys rotated periodically (see [Tenant Management](Tenant-Management#rotate-api-key)).
