# Development

## Prerequisites

- Rust 1.94.1 or newer; CI and Docker use Rust 1.98.0.
- Docker Desktop/Engine for the supported integration boundary.
- PostgreSQL client tools only when using `tenants-cli` on the host.
- tmux only for `make dev`.

## Commands

```bash
make run          # cargo run
make test         # unit tests
make verify       # rustfmt + unit tests + strict Clippy
make integration  # fresh PostgreSQL + HTTP + FTP + FTPS + mock S3/CMS
make package      # optimized native binary
```

The integration script generates a disposable self-signed FTPS certificate, applies migrations to an empty PostgreSQL database, seeds a fictional tenant, exercises the tenant CLI, verifies HTTP statuses and metrics authorization, uploads through HTTP/plain FTP/explicit FTPS, proves concurrent same-user FTP sessions, checks S3 object paths plus callback payloads, and validates the bounded metric scrape with Prometheus `promtool`. It deletes its containers, volume, and certificate afterward.

The local Compose stack includes dependency containers only for development. The deployable Colombo application is still one process in one container.

## Project layout

```text
src/
  config.rs  cms.rs  db.rs  domain.rs  ftp.rs
  http.rs    metrics.rs  naming.rs  upload.rs
  lib.rs     main.rs
migrations/0001_init.sql
tests/e2e.sh
tests/mock_services.py
compose.yaml
Dockerfile
```

Never use the local mock endpoint override or fictional credentials in production.
