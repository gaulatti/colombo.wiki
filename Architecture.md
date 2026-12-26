# Architecture

Colombo carries a picture from a camera to a newsroom CMS. Its central promise: once the camera is told a picture was sent, that picture survives a restart of Colombo.

## Runtime

Colombo v2 is one Tokio process with these modules:

| Module | Responsibility |
| --- | --- |
| Axum HTTP | `/`, `POST /upload`, receipt lookup, health, protected Prometheus exposition |
| libunftp | FTP and optional explicit FTPS control/data channels |
| SQLx | Tenant lookup and embedded PostgreSQL migrations |
| CMS client | Credential validation, sequence allocation, photo callback |
| Upload service | S3 delivery, credential refresh, asynchronous orchestration |
| Naming renderer | Versioned CMS-owned naming policy and EXIF capture time |

Each authenticated FTP connection owns an isolated session handle. Concurrent connections using the same username cannot overwrite one another's assignment or temporary S3 credentials. Each session also receives files in its own private directory under `ftp-incoming`, so cameras sending the same filename at once never share a file. The directory is removed when the session and any open transfer end, and leftovers are cleared at startup. Sessions start empty: folders are created when a camera enters or uploads to them, and `REST` can resume a partial only within the same connection. An offset beyond the bytes held is refused. Passive data ports are prebound. If a persistent client sends another `PASV` or `EPSV` command, Colombo retires both the prior reservation and any prior accepted data socket still waiting for a transfer command before installing the replacement. An in-progress `STOR` already owns its socket and is not cancelled by that replacement.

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
    Colombo->>Disk: hash and fsync bytes + private operation context
    Colombo-->>Client: FTP 226 or HTTP 202
    Colombo->>S3: PutObject asynchronously
    S3-->>Colombo: success
    Colombo->>CMS: photo callback asynchronously
```

The client acknowledgement means durable local acceptance, not completed S3 delivery. An atomic spool entry contains the bytes, checksum, receipt, and private retry context before HTTP `202` or FTP `226`. Eight workers limit S3 work to eight active operations and callbacks to four. HTTP temporary files remain owned until durable acceptance or rejection and are then removed; the durable spool owns recovery. FTP ingress copies are removed after durable acceptance. Both listeners support graceful Ctrl+C shutdown.

The upload scheduler checks only pending operations for due retries each second. A full spool scan runs at startup and every minute to discover work from another process, apply receipt retention, and refresh spool and queue gauges. Workers update their pending entries when a job changes state, so local retries keep their one-second scheduling precision. Terminal receipts stay readable through the receipt endpoint until their retention deadline; cleanup can occur within the following minute.

## Failure behavior

S3 delivery and the CMS callback each have a budget of five attempts. The S3 key and callback payload stay the same across attempts, and per-operation file locks stop two processes from working on the same picture.

- S3 `ExpiredToken`, `RequestExpired`, or `InvalidToken`: the shared durable worker revalidates using the persisted validation key and retries S3 within the five-attempt upload budget. This applies to both HTTP- and FTP-accepted operations.
- S3 denial or a denied refresh (including a changed assignment): terminal `dependency_denied`; only an associated live FTP session is invalidated, since HTTP has no persistent session.
- Refresh unavailability: retryable, not terminal.
- Refreshed credentials that are still expired: a bounded retry; the session is kept.
- Callback 4xx: terminal `dependency_denied`; the FTP session is invalidated when one is associated with the operation.
- Callback 5xx/network failures: bounded retries after delivery; terminal only when the callback budget is exhausted.
- Other background failures: record/log the failure after the client has already received `226` or `202`.
- Missing or malformed startup configuration fails explicitly. No production credentials are logged.

## Persistence

Tenant registration is persisted in PostgreSQL. Upload operations, retry budgets, delivery state, and private context are persisted in the spool directory selected by `COLOMBO_SPOOL_PATH` so workers can recover after a process restart. Compose and the deploy workflow set that path to `/var/lib/colombo/spool` and mount the named Docker volume `colombo-spool` there, so the spool survives container replacement. When `COLOMBO_SPOOL_PATH` is unset or blank, the application falls back to a `colombo-spool` directory under the system temporary directory, which carries no durability guarantee; the spool path is configuration, and a missing volume mount does not change an explicitly configured path. Confirmed receipts remain for seven days; failed receipts and quarantined bytes for 30 days; expired receipt tombstones for another 30 days. Operators may remove an expired operation directory and its matching quarantine file earlier, but must not edit live entries. FTP session handles remain in memory. Amazon S3 remains the destination object store.

## Observability

The protected Prometheus scrape preserves the v1 domain contract: `colombo_build_identity`, `colombo_ftp_sessions_active`, both upload queue gauges, authentication and FTP lifecycle counters, upload outcomes, CMS/S3 duration histograms, and retry outcomes. Controlled labels retain the established `source`, `stage`, `queue`, `dependency`, `operation`, `result`, and `event` vocabulary. They never contain usernames, assignment IDs, filenames, buckets, URLs, or exception text. Rust replaces JVM/process collector details; consumers should use the Colombo-owned families for service alerts and capacity decisions.

CMS sequence allocation records exactly one dependency duration outcome after the allocation completes. Connection failures, truncated response bodies, unsuccessful HTTP statuses, and invalid sequence payloads use `dependency="cms"`, `operation="sequence"`, and `result="error"`; only a complete valid positive sequence is a success. This follows the validation failure accounting and prevents a successful response header from masking a failed allocation.

Spool operation counts, oldest ages, and queue depth gauges refresh once per minute. Event and retry counters continue to update when operations occur.

## Runtime profile

The migration benchmark used identical one-CPU, 512 MiB Docker limits and empty-schema startup for both implementations. Three-run medians were 18.5 MB versus 148.5 MB for the runtime image, 255 ms versus 9.94 s to become healthy, and 1.281 MiB versus 235.6 MiB at idle for Rust v2 versus Java v1. Rust handled 18.41 times the HTTP root throughput and 4.23 times the FTP connection churn. See [the method and full results](https://github.com/gaulatti/colombo/blob/main/benchmarks/RESULTS.md). These figures measure listener/runtime overhead rather than external CMS or S3 latency.
