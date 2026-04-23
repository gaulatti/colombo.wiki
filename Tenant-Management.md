# Tenant Management

A **tenant** is a single FTP user account and its associated CMS integration. Every FTP login resolves to exactly one tenant record.

## Database Schema

```sql
CREATE TABLE IF NOT EXISTS tenants (
    id                  BIGSERIAL       PRIMARY KEY,
    name                VARCHAR(255)    NOT NULL UNIQUE,
    ftp_username        VARCHAR(255)    NOT NULL UNIQUE,
    api_key             VARCHAR(255)    NOT NULL,
    validation_endpoint VARCHAR(1024)   NOT NULL,
    photo_endpoint      VARCHAR(1024)   NOT NULL
);
```

Managed by Flyway (`V1__init.sql`). Never alter this table manually in production — add a new migration file instead.

| Column | Description |
|---|---|
| `id` | Auto-increment surrogate key |
| `name` | Human-readable display name, unique |
| `ftp_username` | FTP login name; must be unique across all tenants |
| `api_key` | Secret sent as `X-Colombo-API-Key` on every CMS request; auto-generated on creation |
| `validation_endpoint` | Full URL of the CMS endpoint that validates FTP passwords |
| `photo_endpoint` | Full URL of the CMS endpoint called after a successful S3 upload |

## Tenant CLI

The interactive CLI wraps `psql` and requires the same database variables as the main application.

```bash
make tenants
# or directly:
./scripts/tenants-cli.sh
```

The CLI reads `DATABASE_URL` / `DATABASE_USER` / `DATABASE_PASSWORD` from `.env` (or environment). It parses the JDBC URL to extract host, port, and database name automatically.

### Menu

```
Colombo Tenant Manager
DB: localhost:5432/colombo

1) List tenants
2) View tenant by id
3) Create tenant
4) Update tenant
5) Rotate tenant API key
6) Delete tenant
7) Exit
```

### List Tenants

Displays `id`, `name`, and `ftp_username` for all tenants.

### View Tenant

Shows all columns (including the `api_key`) for a single tenant identified by `id`.

### Create Tenant

Prompts for:

| Field | Required | Notes |
|---|---|---|
| Name | Yes | Display name |
| FTP username | Yes | Must be unique |
| Validation endpoint | Yes | Full URL |
| Photo endpoint | Yes | Full URL |

The API key is **auto-generated** (URL-safe random token prefixed `ck_`). It is printed once at creation — copy it immediately and share it with the CMS operator.

### Update Tenant

Loads current values and presents them as defaults. Press Enter to keep a field unchanged. The `api_key` is shown read-only and cannot be changed here — use **Rotate API key** instead.

### Rotate API Key

Generates a new `ck_`-prefixed API key for a specific tenant. Requires typing `ROTATE` to confirm. The new key is printed once — ensure the CMS is updated before the old key is discarded.

### Delete Tenant

Permanently removes the tenant record. Requires typing `DELETE` to confirm. Active FTP sessions for that tenant will fail on the next operation (session eviction happens naturally on the next CMS call).

## Manual SQL

For scripted or batch operations you can run SQL directly:

```sql
-- List all tenants
SELECT id, name, ftp_username FROM tenants ORDER BY id;

-- Create (supply your own api_key)
INSERT INTO tenants (name, ftp_username, api_key, validation_endpoint, photo_endpoint)
VALUES ('Acme', 'acme', 'ck_...', 'https://cms.example.com/ftp/validate', 'https://cms.example.com/ftp/photo');

-- Delete
DELETE FROM tenants WHERE id = 1;
```
