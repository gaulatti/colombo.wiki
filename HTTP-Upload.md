# HTTP upload

Cameras use [FTP](Camera-Setup). Apps and scripts can send the same pictures over HTTP and follow each one until the CMS confirms it. The username and key are the same.

## Send a picture

```bash
curl -X POST https://colombo.example.com/upload \
  -H 'X-Colombo-Username: photographer' \
  -H 'X-Colombo-Password: cms-key' \
  -F file=@photo.jpg
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{"status":"accepted","assignment_id":"abc-123","operation_id":"<uuid>"}
```

`202` means the picture is safely on Colombo's disk, not that it has reached the CMS. Keep the `operation_id` to follow it.

| Status | Meaning |
| --- | --- |
| `400` | Missing header, missing or empty `file`, or malformed multipart request |
| `401` | The key was denied, or the CMS could not be reached to check it |
| `404` | No newsroom is registered for the username |
| `413` | The whole request, including multipart headers and boundaries, is over 100 MiB |
| `500` | Colombo could not look up the newsroom or store the file |

A rejected request creates no operation. The FTP-only master password is never accepted here.

## Follow the delivery

```bash
curl https://colombo.example.com/uploads/OPERATION_ID \
  -H 'X-Colombo-Username: photographer' \
  -H 'X-Colombo-Password: cms-key'
```

| State | Meaning |
| --- | --- |
| `accepted` | On Colombo's disk, waiting for delivery |
| `uploading` | Being sent to storage |
| `delivered` | In storage; the CMS has not confirmed yet |
| `callback-confirmed` | The CMS has been told and accepted it |
| `failed` | Delivery stopped; see `failure_code` |
| `expired` | The receipt is past its retention period |

A receipt contains the assignment, protocol, size, SHA-256 checksum, timestamps, attempt counts, and any failure code. It never contains credentials, local paths, bucket names, object keys, or raw errors.

| Status | Meaning |
| --- | --- |
| `200` | Receipt found |
| `400` | Missing header |
| `401` | Unknown username or denied key |
| `404` | Unknown operation, or it belongs to another newsroom or assignment |
| `410` | The receipt has expired |
| `503` | The CMS could not be reached to check the key |

FTP uploads get an operation ID too. It is written to the server log, because FTP has no way to return it to the camera. See [Architecture](Architecture#persistence) for how long receipts are kept.
