# Tenant Management

Each FTP username maps to one CMS tenant. The Rust rewrite preserves the existing PostgreSQL table and data without an engine or schema migration:

```sql
CREATE TABLE IF NOT EXISTS tenants (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL UNIQUE,
    ftp_username VARCHAR(255) NOT NULL UNIQUE,
    api_key VARCHAR(255) NOT NULL,
    validation_endpoint VARCHAR(1024) NOT NULL,
    photo_endpoint VARCHAR(1024) NOT NULL
);
```

SQLx embeds `migrations/0001_init.sql` and applies it before either listener starts when `FLYWAY_ENABLED=true`. Its migration bookkeeping table is separate; the `tenants` contract is unchanged.

The interactive `tenants-cli` command remains available both from the host and the production container:

```bash
make tenants
docker exec -it colombo-backend tenants-cli
```

It supports list, view, create, update, API-key rotation, and confirmed deletion. It reads `DATABASE_URL`, `DATABASE_USER`, and `DATABASE_PASSWORD`, with the same legacy `DB_*` aliases as v1. The CLI expects a JDBC-form PostgreSQL URL.

Tenant API keys and CMS credentials are sensitive. Do not include them in logs, fixtures, screenshots, metrics labels, or source control.
