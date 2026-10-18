# CMS Integration

## Validation

Colombo calls the tenant's `validation_endpoint` on FTP login, FTP credential refresh, and every HTTP upload:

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

{"status":"accepted","assignment_id":"abc-123"}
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

All CMS requests carry `X-Colombo-API-Key`. FTP callback 4xx invalidates that connection's session. HTTP is stateless. Callback 5xx/network errors do not evict an FTP session but do fail the background operation.

## FTP credential refresh

Only the FTP path refreshes S3 credentials. On `ExpiredToken`, `RequestExpired`, or `InvalidToken`, Colombo revalidates the connection's stored validation key and retries S3 once. Refresh denial/error, invalid refreshed data, or a denied/expired retry invalidates that connection. Other S3 errors do not evict it.

The master-password support mode creates the same synthetic session as v1 without upload credentials; it is a validation bypass, not a source of usable S3 credentials.
