# CMS Integration

Colombo relies on the CMS for two things: **credential validation** before upload and **upload notification** after each file is successfully pushed to S3. Colombo holds no long-lived AWS keys — all S3 credentials are issued by the CMS.

## Tenant Configuration

Each tenant row in Colombo must reference two CMS URLs:

| Field | Description |
|---|---|
| `validation_endpoint` | Called on FTP login (and on credential refresh) |
| `photo_endpoint` | Called after each successful S3 upload |
| `api_key` | Secret included in every request as `X-Colombo-API-Key` |

---

## 1. Credential Validation Endpoint

### When it is called

- On FTP `USER` + `PASS` (normal login flow).
- On credential refresh when an S3 upload fails with expired STS credentials (without requiring a full re-login).
- On each HTTP `POST /upload` request.

### Request

```
POST <tenant.validation_endpoint>
X-Colombo-API-Key: <tenant.api_key>
Content-Type: application/json

{
  "key": "<ftp_password>"
}
```

### Success Response — `200 OK`

```json
{
  "assignmentId": "abc-123",
  "upload": {
    "accessKeyId":     "ASIA...",
    "secretAccessKey": "...",
    "sessionToken":    "...",
    "region":          "us-east-1",
    "bucket":          "tenant-upload-bucket",
    "keyPrefix":       "assignments/abc-123/",
    "expiresAt":       "2026-04-23T13:00:00Z"
  }
}
```

All eight fields (`assignmentId` + the seven `upload` fields) are required. A `200` response that is missing any of them is treated as a validation failure and the login is rejected.

### Credential Contract

- Credentials **must** be temporary STS-style tokens — not long-lived IAM keys.
- `expiresAt` should allow enough time for the expected upload duration. If credentials expire mid-upload, Colombo will attempt one automatic refresh.
- `keyPrefix` should scope writes to a specific assignment path (e.g. `assignments/abc-123/`) to enforce least-privilege.

### Failure Handling

| Scenario | Colombo behaviour |
|---|---|
| HTTP 4xx | Login/request rejected (credentials invalid/unknown) |
| HTTP 5xx or network error | Login/request rejected (upstream failure) |
| `200` with missing/invalid fields | Login/request rejected |

---

## 2. Photo Callback Endpoint

### When it is called

After each file is successfully written to S3 through FTP `STOR` or HTTP `POST /upload`.

### Request

```
POST <tenant.photo_endpoint>
X-Colombo-API-Key: <tenant.api_key>
Content-Type: application/json

{
  "assignment_id": "<assignmentId>",
  "s3_url":        "s3://<bucket>/assignments/<assignmentId>/<filename>"
}
```

### Success Response — `200 OK`

No body is expected.

### Failure Handling

| Scenario | Colombo behaviour |
|---|---|
| HTTP 4xx | Session evicted; upload processing fails |
| HTTP 5xx or network error | Upload processing fails |
| Any non-`200` | Upload processing fails |

---

## Automatic Credential Refresh

If an S3 upload fails with `ExpiredToken`, `RequestExpired`, or `InvalidToken`:

1. Colombo re-posts the original FTP password to `validation_endpoint` (same request format).
2. If the CMS returns new credentials, the upload is retried once.
3. If refresh is denied (4xx) or fails (5xx / network), the session is evicted and the upload fails.

The CMS must therefore treat the refresh call identically to the initial login call.

---

## HTTP Upload Endpoint

Colombo also exposes a stateless HTTP upload endpoint for clients that cannot or should not use FTP.

### Request

```
POST /upload
Content-Type: multipart/form-data
X-Colombo-Username: <ftp_username>
X-Colombo-Password: <cms credential key>

file=<binary file part>
```

`X-Colombo-Username` is matched against `tenants.ftp_username`. `X-Colombo-Password` is sent to the tenant's `validation_endpoint` as `{ "key": "<password>" }`, using the same CMS validation contract as FTP login.

### Success Response — `200 OK`

```json
{
  "s3_url": "s3://tenant-upload-bucket/assignments/abc-123/photo.jpg",
  "assignment_id": "abc-123"
}
```

### Error Responses

| Scenario | Response |
|---|---|
| Missing/blank `X-Colombo-Username` | `400 Bad Request` |
| Missing or empty `file` part | `400 Bad Request` |
| Unknown tenant username | `404 Not Found` |
| CMS rejects credentials or returns invalid validation data | `401 Unauthorized` |
| Temp-file write, S3 upload, or photo-callback failure | `500 Internal Server Error` |

### Security Notes

- The endpoint is intentionally permitted by Spring Security; it performs its own CMS credential validation through `ColomboUserManager.validateForUpload()`.
- The master-password bypass does **not** apply to HTTP uploads. HTTP clients must present real CMS credentials.
- CSRF is disabled because this is a stateless API endpoint authenticated by custom request headers, not browser cookies.
- Use HTTPS in production; the password header is sensitive.

---

## Master Password Support Mode

Colombo supports an owner-only bypass for support operations.

| Config key | `COLOMBO_MASTER_PASSWORD` (legacy fallback: `COLOMBO_DEV_PASSWORD`) |
|---|---|
| **Effect** | When the FTP password matches this value, the CMS `validation_endpoint` is **not** called. A synthetic support session is created with a placeholder assignment ID. |
| **Scope** | FTP only. Bypasses validation only. The `photo_endpoint` callback is still called after every upload. |
| **Warning** | If the CMS is unreachable, uploads may still fail at the callback step. |

Keep this value secret and rotate it periodically. Store it as an environment secret — never in source control.

---

## CMS Implementation Checklist

- [ ] Implement `POST /ftp/validate` (or equivalent) matching the request/response contract above.
- [ ] Implement `POST /ftp/photo-callback` (or equivalent) matching the request above.
- [ ] Validate `X-Colombo-API-Key` strictly per tenant; reject unknown or mismatched keys.
- [ ] Return `assignmentId` + all seven `upload` fields on successful validation.
- [ ] Issue **short-lived, least-privilege** STS credentials scoped to the assignment key prefix.
- [ ] Keep `validation_endpoint` latency low — it runs inline with FTP login and HTTP upload requests.
- [ ] Use HTTPS for both endpoints in production.
- [ ] Monitor the `photo_endpoint` — failures block upload completion in Colombo.

---

## HTTP / Security Expectations

- Both endpoints must accept `Content-Type: application/json`.
- Responses must be deterministic JSON (no trailing characters, no HTML error pages).
- HTTPS is mandatory in production.
- Temporary credentials must be scoped to the minimum necessary S3 prefix and actions (`s3:PutObject` only).
- Static IAM keys must never be returned — only STS session credentials.
