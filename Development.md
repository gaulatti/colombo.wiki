# Development

## Prerequisites

- Rust 1.94.1 or newer; CI and Docker use Rust 1.98.0.
- Docker Desktop/Engine for the supported integration boundary.
- PostgreSQL client tools only when using `tenants-cli` on the host.
- tmux only for `make dev`.

## Commands

```bash
make run          # cargo run
make test         # disposable PostgreSQL + all Rust test targets
make verify       # rustfmt + all Rust test targets + strict Clippy
make integration  # fresh PostgreSQL + HTTP + FTP + FTPS + mock S3/CMS
make package      # optimized native binary
```

The integration script generates a disposable self-signed FTPS certificate, applies migrations to an empty PostgreSQL database, seeds a fictional tenant, exercises the tenant CLI, verifies HTTP statuses and metrics authorization, uploads through HTTP/plain FTP/explicit FTPS, proves concurrent same-user FTP sessions, checks S3 object paths plus callback payloads, and validates the bounded metric scrape with Prometheus `promtool`. It deletes its containers, volume, and certificate afterward.

The local Compose stack includes dependency containers only for development. The deployable Colombo application is still one process in one container.

## Send a test picture

The Compose stack includes a stand-in CMS and S3. Start it, then register a test newsroom that points at the stand-in:

```bash
docker compose up --build --wait
```

```bash
docker compose exec postgres psql -U colombo -d colombo -c "INSERT INTO tenants (name, ftp_username, api_key, validation_endpoint, photo_endpoint) VALUES ('Test newsroom', 'photographer', 'tenant-api-key', 'http://mocks:18080/validate', 'http://mocks:18080/photo')"
```

Send a picture as a camera would, over passive FTP:

```bash
curl -T photo.jpg --user photographer:secret ftp://127.0.0.1:2121/
```

Then ask the stand-in CMS what it received:

```bash
docker compose exec mocks wget -qO- http://127.0.0.1:18080/state
```

The picture appears under `callbacks` with its assignment. The key `naming` instead of `secret` also shows CMS-controlled file naming. `docker compose down -v` removes everything.

## Project layout

```text
src/
  config.rs  cms.rs  db.rs  domain.rs  ftp.rs
  http.rs    metrics.rs  naming.rs  spool.rs
  upload.rs  lib.rs      main.rs
  mcp/
migrations/0001_init.sql
tests/e2e.sh
tests/mock_services.py
compose.yaml
Dockerfile
```

Never use the local mock endpoint override or fictional credentials in production.

## Complete coverage

`make test` and `make verify` start the PostgreSQL service in `compose.test.yaml`
on loopback port `55436`. Tests use isolated schemas and fictional fixtures. The local test database uses memory-backed storage. Test concurrency defaults to four
workers through Make and CI; `RUST_TEST_THREADS` can override it.
Both Make targets remove the service on exit. `make test-db-stop` removes a
manually started database. When invoking Cargo directly, `COLOMBO_TEST_DATABASE_URL`
must select a disposable test database. Unit fixture schemas live only for that
database's lifetime; the fixtures do not drop them, so removal happens when Make
or CI tears down the disposable database. CI removes its service with the runner.

The suite covers real database lookups and migrations, CMS responses, FTP session
isolation and storage, naming and EXIF metadata, HTTP multipart streaming and
disk failures, durable recovery, credential refresh, retry exhaustion, callbacks,
receipts, retention, scheduling, and HTTP/FTP/FTPS process shutdown. S3 tests use
local endpoints; no real AWS request is needed.

For the exact CI line/branch gate, use `nightly-2026-10-01` with
`llvm-tools-preview` and `cargo-llvm-cov 0.8.7`:

```sh
make test-db
cargo +nightly-2026-10-01 llvm-cov clean --workspace
cargo +nightly-2026-10-01 llvm-cov --locked --all-targets --all-features --branch \
  --no-cfg-coverage --no-cfg-coverage-nightly --json --output-path coverage.json
python3 .clouseau-ci/src/check_coverage.py coverage.json src
```

The checker comes from the Clouseau checkout pinned by `backend-ci.yml` at
`.clouseau-ci`; check out that exact revision before running the command. The
same checkout is required by the workflow integration tests in `.github/tests`.

Cleaning workspace coverage artifacts preserves dependency caches while ensuring
that stale executables from an older dependency graph do not enter the report.
Normal application configuration remains active during instrumentation.
