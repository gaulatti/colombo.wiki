# CMS Integration

## Validation

Colombo calls the tenant's `validation_endpoint` on FTP login, credential refresh, and every HTTP upload:

```http
POST /tenant-validation
X-Colombo-API-Key: <tenant.api_key>
Content-Type: application/json

{"key":"<client credential>"}
```

Success is any 2xx response containing a nonblank `assignmentId` and all seven nonblank upload fields: `accessKeyId`, `secretAccessKey`, `sessionToken`, `region`, `bucket`, `keyPrefix`, and `expiresAt`. A 4xx is denial; network/5xx is an upstream error. Either rejects client authentication.

An optional `namingPolicy` must itself be valid and requires a nonblank `sequenceEndpoint`. Colombo resolves a relative sequence endpoint against the configured validation endpoint, while an absolute endpoint remains authoritative. The CMS must return the route actually exposed by its deployed application; Colombo does not invent or rewrite route prefixes. Policy version 1 supports literal segments and these placeholders: `assignmentSlug`, `assignmentKey`, `originalStem`, `originalExtension`, `capturedDate`, `capturedTime`, `uploadedDate`, `uploadedTime`, and `sequence`. Invalid or unsafe generated paths fail closed.

## HTTP acceptance

`POST /upload` requires multipart field `file` and headers `X-Colombo-Username` and `X-Colombo-Password`. The complete multipart request limit is 100 MiB, including multipart headers and boundaries. Oversized requests return HTTP `413` with `{"error":"Upload exceeds the size limit"}`, whether the limit is reached inside the file or in another field. Rejection removes temporary upload bytes and creates no durable operation or receipt. Malformed multipart requests return `400`; temporary file creation, write, or sync failures return `500`.

After CMS validation and a completed local temporary write, Colombo returns:

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{"status":"accepted","assignment_id":"abc-123","operation_id":"<uuid>"}
```

S3 and the callback continue asynchronously. Therefore a `202` is not proof of final S3 delivery. The FTP acknowledgement has the same boundary: `226` follows local write and queueing.

The FTP master-password bypass is intentionally unavailable over HTTP.

## Photo callback

After S3 succeeds, Colombo POSTs any 2xx-accepted callback:

```json
{
  "assignment_id": "abc-123",
  "s3_url": "s3://bucket/prefix/target.jpg",
  "original_filename": "camera-name.JPG",
  "target_filename": "rendered/path/target.jpg"
}
```

All CMS requests carry `X-Colombo-API-Key`. A callback 4xx is a terminal dependency denial: the receipt records `dependency_denied`, accepted bytes are quarantined, and an associated live FTP session is invalidated. HTTP operations have no persistent FTP session to invalidate. Callback 5xx/network errors do not evict an FTP session; they schedule bounded retries after delivery and become terminal only when the callback budget is exhausted.

## S3 credential refresh

The shared durable upload worker handles both HTTP- and FTP-accepted operations, so credential refresh is not restricted to FTP. On `ExpiredToken`, `RequestExpired`, or `InvalidToken`, Colombo revalidates using the persisted validation key and retries S3 within the five-attempt upload budget.

- A successful refresh with the same assignment replaces the stored credentials and retries S3; an associated live FTP session receives the refreshed session data.
- A denied refresh, a changed assignment, or a missing validation key is terminal `dependency_denied`; only an associated live FTP session is invalidated.
- Refresh unavailability is retryable, not terminal.
- A refreshed credential that is still expired schedules a bounded retry rather than evicting the session.

Other S3 errors do not evict an FTP session.

The master-password support mode creates the same synthetic session as v1 without upload credentials; it is a validation bypass, not a source of usable S3 credentials.
