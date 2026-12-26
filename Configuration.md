# Configuration

Colombo loads the repository `.env` and then `../.env` when present. Explicit process environment values remain authoritative.

## Server

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `8080` | HTTP listener |
| `COLOMBO_FTP_ENABLED` | `true` | Enables the FTP listener; legacy `colombo.ftp.enabled` is accepted |
| `COLOMBO_FTP_PORT` | `2121` | FTP/explicit-FTPS control listener |
| `COLOMBO_FTP_PASSIVE_PORTS` | `60000-60100` | Inclusive passive data range |
| `COLOMBO_FTP_PASSIVE_EXTERNAL_ADDRESS` | unset | IP or DNS name advertised to passive clients |

Colombo prebinds the configured passive range. The host firewall, router/NAT,
and container port publication must expose that same inclusive range. A new
`PASV` or `EPSV` command on an existing control session supersedes the prior
waiting endpoint, preventing persistent camera clients from accumulating stale
five-minute data channels.

## PostgreSQL

| Variable | Default | Legacy fallback |
| --- | --- | --- |
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/colombo` | `DB_URL` |
| `DATABASE_USER` | `colombo` | `DB_USERNAME` |
| `DATABASE_PASSWORD` | `colombo` | `DB_PASSWORD` |
| `FLYWAY_ENABLED` | `true` | none; retains its v1 name and controls SQLx migrations |

Both JDBC-prefixed and ordinary PostgreSQL URLs are accepted by the application. `tenants-cli` expects the JDBC form.

## Durable spool

| Variable | Default | Description |
| --- | --- | --- |
| `COLOMBO_SPOOL_PATH` | `<system temp dir>/colombo-spool` | Root of the durable spool holding accepted bytes, receipts, retry state, and private operation context |

When `COLOMBO_SPOOL_PATH` is unset or blank, the application falls back to a
`colombo-spool` directory under the system temporary directory. That fallback
carries no durability guarantee across container replacement or host restarts.
Compose and the deploy workflow instead set `COLOMBO_SPOOL_PATH=/var/lib/colombo/spool`
and mount the named Docker volume `colombo-spool` at that path, so accepted
operations survive container replacement. The FTP ingress directory is created
under the same spool root.

## Security and operations

| Variable | Default | Description |
| --- | --- | --- |
| `COLOMBO_MASTER_PASSWORD` | unset | FTP-only support bypass; `COLOMBO_DEV_PASSWORD` remains a fallback |
| `COLOMBO_METRICS_TOKEN` | unset | Enables authenticated Prometheus exposition; if set it must be at least 16 characters |
| `COLOMBO_BUILD_VERSION` | `development` | Build identity metric label; deployment supplies the Git SHA |

## HTTP routes

| Route | Access |
| --- | --- |
| `POST /upload`, `GET /uploads/{operation_id}` | Newsroom username and key; see [HTTP upload](HTTP-Upload) |
| `GET /actuator/health` | Public; checks PostgreSQL |
| `GET /actuator/prometheus` | `Authorization: Bearer $COLOMBO_METRICS_TOKEN` |
| `/mcp` and its sign-in routes | See [MCP](MCP), which also lists its environment variables |

`GET /` redirects; unknown routes return `401`.

If the metrics token is absent, `/actuator/prometheus` always returns `401`. Health remains public and does not disclose details.

The tenant administration CLI displays stored API keys only as `[configured]`
or `[missing]`. It reveals a key only at creation or explicit rotation, when the
operator must capture the newly generated value.

## Explicit FTPS

| Variable | Default | Description |
| --- | --- | --- |
| `COLOMBO_FTPS_CERTIFICATE_PATH` | unset | PEM certificate/full chain |
| `COLOMBO_FTPS_PRIVATE_KEY_PATH` | unset | PEM private key |

Both paths must be set together. Their presence adds explicit FTPS (`AUTH TLS`) on the ordinary FTP port; plaintext FTP remains available for compatibility. Mount certificates read-only. A host-managed Let's Encrypt certificate works well: mount `/etc/letsencrypt` read-only so renewal does not bake certificate material into the image. See [Deployment](Deployment#ftps-certificate).

`AWS_ENDPOINT_URL_S3` is an AWS SDK-standard override used by local integration tests. Production does not set it and uses Amazon S3.
