# Colombo Wiki

Colombo is a multi-tenant upload gateway implemented as one Rust process and one deployable container. The process owns an HTTP listener and a persistent FTP/explicit-FTPS listener, validates tenant credentials through the tenant CMS, writes with short-lived credentials to Amazon S3, and posts completion callbacks.

The Java v1 source remains available on `archive/v1-java`.

| Page | Contents |
| --- | --- |
| [Architecture](Architecture) | Process structure, acknowledgement boundary, upload flow |
| [Configuration](Configuration) | Environment contract, FTPS, metrics |
| [Development](Development) | Rust and Docker workflows, verification |
| [Deployment](Deployment) | On-premises container, ports, certificate mount, CI/CD |
| [Tenant Management](Tenant-Management) | PostgreSQL schema and tenant CLI |
| [CMS Integration](CMS-Integration) | Validation, naming policy, callbacks, refresh behavior |

Quick start:

```bash
cp .env.example .env
docker compose up --build --wait
docker compose exec colombo tenants-cli
```

Host defaults are HTTP `8080`, FTP/explicit FTPS `2121`, and passive FTP `60000-60100`. Colombo is intentionally a persistent on-premises service: FTP control and passive data connections require a continuously reachable listener.
