# Architecture

## Runtime

Colombo v2 is one Tokio process with these modules:

| Module | Responsibility |
| --- | --- |
| Axum HTTP | `/`, `POST /upload`, health, protected Prometheus exposition |
| libunftp | FTP and optional explicit FTPS control/data channels |
| SQLx | Tenant lookup and embedded PostgreSQL migrations |
| CMS client | Credential validation, sequence allocation, photo callback |
| Upload service | S3 delivery, one-time credential refresh, asynchronous orchestration |
| Naming renderer | Versioned CMS-owned naming policy and EXIF capture time |

Each authenticated FTP connection owns an isolated session handle. Concurrent connections using the same username cannot overwrite one another's assignment or temporary S3 credentials. Passive data ports are prebound. If a persistent client sends another `PASV` or `EPSV` command, Colombo retires both the prior reservation and any prior accepted data socket still waiting for a transfer command before installing the replacement. An in-progress `STOR` already owns its socket and is not cancelled by that replacement.

## Acceptance boundary

```mermaid
sequenceDiagram
    participant Client
    participant Colombo
    participant CMS
    participant Disk as Local disk
    participant S3
    Client->>Colombo: FTP login or HTTP headers
    Colombo->>CMS: POST validation key
    CMS-->>Colombo: assignment + temporary S3 credentials
    Client->>Colombo: file body
    Colombo->>Disk: complete local write
    Colombo-->>Client: FTP 226 or HTTP 202
    Colombo->>S3: PutObject asynchronously
    S3-->>Colombo: success
    Colombo->>CMS: photo callback asynchronously
```

The client acknowledgement means local acceptance, not durable S3 delivery. This is the same externally visible behavior as v1. S3 work is limited to eight active operations and callbacks to four; queued Tokio tasks preserve fast client acknowledgements. HTTP temporary files are deleted after the S3 attempt. FTP files remain available in the shared temporary FTP filesystem.

The upload scheduler checks only pending operations for due retries each second. A full spool scan runs at startup and every minute to discover work from another process, apply receipt retention, and refresh spool and queue gauges. Workers update their pending entries when a job changes state, so local retries keep their one-second scheduling precision. Terminal receipts stay readable through the receipt endpoint until their retention deadline; cleanup can occur within the following minute.

## Failure behavior

- FTP S3 `ExpiredToken`, `RequestExpired`, or `InvalidToken`: revalidate the connection's stored key once and retry.
- S3 denial or failed refresh: invalidate that FTP connection's session.
- Callback 4xx: invalidate the FTP session; HTTP has no persistent session to invalidate.
- Other background failures: record/log the failure after the client has already received `226` or `202`.
- Missing or malformed startup configuration fails explicitly. No production credentials are logged.

## Persistence

Only tenant registration is persisted in PostgreSQL. Upload jobs and FTP sessions are in memory, matching v1. Amazon S3 remains the object store. The rewrite adds no GCP dependency and no second application service.

## Observability

The protected Prometheus scrape preserves the v1 domain contract: `colombo_build_identity`, `colombo_ftp_sessions_active`, both upload queue gauges, authentication and FTP lifecycle counters, upload outcomes, CMS/S3 duration histograms, and retry outcomes. Controlled labels retain the established `source`, `stage`, `queue`, `dependency`, `operation`, `result`, and `event` vocabulary. They never contain usernames, assignment IDs, filenames, buckets, URLs, or exception text. Rust replaces JVM/process collector details; consumers should use the Colombo-owned families for service alerts and capacity decisions.

Spool operation counts, oldest ages, and queue depth gauges refresh once per minute. Event and retry counters continue to update when operations occur.

## Runtime profile

The migration benchmark used identical one-CPU, 512 MiB Docker limits and empty-schema startup for both implementations. Three-run medians were 18.5 MB versus 148.5 MB for the runtime image, 255 ms versus 9.94 s to become healthy, and 1.281 MiB versus 235.6 MiB at idle for Rust v2 versus Java v1. Rust handled 18.41 times the HTTP root throughput and 4.23 times the FTP connection churn. These figures measure listener/runtime overhead rather than external CMS or S3 latency.
