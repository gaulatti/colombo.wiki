# Architecture

## Overview

Colombo is a **stateless-credential, multi-tenant FTP server**. It does not hold long-lived AWS keys. Instead, the CMS issues short-lived STS credentials on every successful FTP login, which Colombo uses exclusively for the duration of that session.

```mermaid
sequenceDiagram
    participant C as FTP Client
    participant UM as ColomboUserManager
    participant CMS as CMS Validation Endpoint
    participant FL as ColomboFtplet
    participant S3 as Amazon S3
    participant CB as CMS Photo Callback

    C->>UM: USER + PASS (FTP)
    UM->>CMS: POST {key}
    CMS-->>UM: {assignmentId, upload{STS}}
    UM->>UM: store SessionData (keyed by ftpUsername)

    C->>FL: STOR filename
    FL->>FL: read SessionData from session map
    FL->>S3: PutObject (STS credentials)
    S3-->>FL: 200 OK
    FL->>CB: POST {assignment_id, s3_url}
    CB-->>FL: 200 OK
```

## Components

### `ColomboApplication`
Spring Boot entry point. Bootstraps the application context.

### `AppConfig`
Declares the shared `RestTemplate` bean used for all outbound HTTP calls.

### `FtpServerConfig`
Wires and starts the embedded Apache FTP Server:

- Creates the shared in-memory `ConcurrentHashMap<String, SessionData>` (session store).
- Instantiates `ColomboUserManager` and `ColomboFtplet`.
- Configures the FTP listener port (`colombo.ftp.port`), passive port range (`colombo.ftp.passive-ports`), and disables anonymous logins.
- Implements `DisposableBean` to stop the server cleanly on Spring context shutdown.

### `ColomboUserManager`
Implements the Apache FTP `UserManager` interface:

| Method | Behaviour |
|---|---|
| `authenticate()` | Posts the FTP password to the CMS validation endpoint; stores `SessionData` on success. Supports master-password bypass. |
| `getUserByName()` | Resolves tenant by FTP username from the database. |
| `doesExist()` | Checks tenant existence in the database. |
| `delete()` / `save()` | No-ops required by the interface; lifecycle is managed by the CMS. |
| `refreshSessionFromValidation()` | Re-validates using the stored validation key; replaces credentials in the session map without requiring re-login. |
| `evictSession()` | Removes a session from the map (called on S3 denial or callback rejection). |

### `ColomboFtplet`
Extends `DefaultFtplet` to intercept FTP lifecycle events:

| Event | Action |
|---|---|
| `onConnect` / `onDisconnect` | Log connection events. |
| `beforeCommand` / `afterCommand` | Debug-log every FTP command and reply. |
| `onUploadEnd` | Triggers upload processing (S3 + callback) with disconnect-on-failure. |
| `afterCommand` (STOR + 2xx) | Secondary upload trigger with default-on-failure (guards against missed `onUploadEnd`). |

Deduplication: a session attribute keyed by `colombo.upload.processed:<argument>` prevents the same `STOR` from being processed twice.

### `SessionData`
In-memory value object holding the state for one active FTP session:

| Field | Description |
|---|---|
| `tenant` | The resolved `Tenant` entity |
| `assignmentId` | CMS-issued assignment identifier for this login |
| `uploadCredentials` | AWS STS credentials (`SessionUploadCredentials`) |
| `validationKey` | The FTP password retained for credential refresh |

### `SessionUploadCredentials`
Holds the temporary AWS credentials returned by the CMS:

`accessKeyId` · `secretAccessKey` · `sessionToken` · `region` · `bucket` · `keyPrefix` · `expiresAt`

`isValid()` returns `true` only when all seven fields are non-blank.

### `Tenant`
JPA entity persisted in the `tenants` table:

| Column | Description |
|---|---|
| `id` | Auto-increment primary key |
| `name` | Human-readable display name (unique) |
| `ftp_username` | FTP login name (unique) |
| `api_key` | Secret sent as `X-Colombo-API-Key` on every CMS call |
| `validation_endpoint` | URL to POST credentials for authentication |
| `photo_endpoint` | URL to POST upload notifications |

### `TenantRepository`
Spring Data JPA repository. Provides `findByFtpUsername(String)` used during FTP auth.

## Upload Flow (detailed)

```mermaid
sequenceDiagram
    participant C as FTP Client
    participant UM as ColomboUserManager
    participant CMS as CMS
    participant FL as ColomboFtplet
    participant S3 as Amazon S3
    participant CB as CMS Photo Callback

    C->>UM: USER ftpUsername
    C->>UM: PASS password
    UM->>CMS: POST {key: password} + X-Colombo-API-Key
    CMS-->>UM: 200 {assignmentId, upload{accessKeyId, secretAccessKey, sessionToken, ...}}
    UM->>UM: SessionData stored in session map
    UM-->>C: 230 Login successful

    C->>FL: STOR filename
    FL->>FL: Look up SessionData
    FL->>FL: Resolve physical file
    FL->>S3: PutObject (bucket, key, STS creds)
    S3-->>FL: 200 OK
    FL->>CB: POST {assignment_id, s3_url}
    CB-->>FL: 200 OK
    FL->>FL: Mark upload processed
    FL-->>C: 226 Transfer complete
```

## Credential Refresh

```mermaid
flowchart TD
    A[S3 PutObject] -->|ExpiredToken / InvalidToken| B[refreshSessionFromValidation]
    B --> C[POST validationKey to CMS]
    C -->|200 + new STS creds| D[Replace SessionData in map]
    D --> E[Retry S3 PutObject]
    E -->|Success| F[Continue → photo callback]
    E -->|Failure| G[Evict session]
    C -->|4xx Denied| G
    C -->|5xx / network error| H[Return ERROR]
```

If an S3 upload fails with `ExpiredToken`, `RequestExpired`, or `InvalidToken`, `ColomboFtplet` calls `ColomboUserManager.refreshSessionFromValidation(username)`. The manager re-posts the stored `validationKey` to the CMS. On success, the session map entry is replaced and the upload is retried once. Denial or retry failure results in session eviction.

## Passive Mode

The FTP data connection uses passive mode. The port range is controlled by `colombo.ftp.passive-ports` (default: `60000-60100`). You only need **one port per concurrent upload**, so if you forward traffic through a home router or NAT device, set this to the smallest range that covers your expected concurrency — even a single port works for one active upload at a time.

Ensure the configured ports are open inbound on any firewall or security group.
