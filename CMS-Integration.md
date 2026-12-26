# CMS contract

Colombo works with any CMS, in any language, that answers the HTTP requests on this page. For working implementations, see [CMS recipes](CMS-Recipes).

| Request | Your CMS | Required |
| --- | --- | --- |
| [Validate a key](#1-validate-a-key) | Says which assignment the key opens, and hands over temporary S3 credentials | Yes |
| [Receive a photo notice](#2-receive-a-photo-notice) | Learns that a picture is in S3 and imports it | Yes |
| [Give the next number](#3-give-the-next-number) | Returns a counter used to name files | Only with a naming policy |

An **assignment** is whatever your CMS files pictures under: a story, an event, a gallery, a post. Colombo only sees its ID. The **key** is what the photographer types as the camera's password. Your CMS decides who gets one, what it opens, and when it stops working.

```mermaid
sequenceDiagram
    participant Camera
    participant Colombo
    participant CMS
    participant S3
    Camera->>Colombo: sign in with key
    Colombo->>CMS: 1. validate key
    CMS-->>Colombo: assignment + S3 credentials
    Camera->>Colombo: picture
    Colombo-->>Camera: received
    Colombo->>CMS: 3. next number (if naming)
    Colombo->>S3: picture
    Colombo->>CMS: 2. photo notice
```

## Rules for every request

- Colombo sends `POST` with a JSON body and the header `X-Colombo-API-Key`. Reject requests with the wrong value. The key is created when you [register the newsroom](Tenant-Management).
- Use HTTPS outside local development: these requests carry keys and credentials.
- Answer within 30 seconds. Colombo does not follow redirects.
- Use the status code to say whether trying again would help: **4xx means no**, **5xx means try later**. Never answer 4xx because something of yours is down.

## 1. Validate a key

Sent to the newsroom's **validation endpoint** when a camera signs in, for each HTTP upload or receipt lookup, and when S3 credentials expire before a picture is delivered.

```json
{"key": "482913370021"}
```

Answer `200`:

```json
{
  "assignmentId": "city-marathon",
  "upload": {
    "accessKeyId": "ASIA…",
    "secretAccessKey": "…",
    "sessionToken": "…",
    "expiresAt": "2027-01-15T18:00:00Z",
    "region": "us-east-1",
    "bucket": "newsroom-pictures",
    "keyPrefix": "assignments/city-marathon/"
  }
}
```

Every field is required and must be nonblank. The credentials must be temporary (they include a session token) and need only `s3:PutObject` under `keyPrefix`.

| Answer | Result |
| --- | --- |
| 2xx, complete | The camera is signed in |
| 4xx, or 2xx with a blank field or invalid naming policy | The key is refused |
| 5xx, timeout, redirect, unreadable JSON, or a missing field | Your CMS is treated as unavailable. The camera cannot sign in, but accepted pictures keep retrying |

Keep a key valid for a while after its assignment ends. If credentials expire while pictures are still waiting, Colombo validates the same key again; a refusal, or a different `assignmentId`, makes those pictures fail for good.

### Naming files

Without a naming policy, Colombo keeps the camera's file name. Cameras reuse names, and a second `IMG_0001.JPG` under the same `keyPrefix` **overwrites the first**. Return a naming policy unless you know names cannot repeat. Add both fields inside `upload`:

```json
{
  "sequenceEndpoint": "sequence",
  "namingPolicy": {
    "version": 1,
    "assignmentSlug": "city-marathon",
    "path": [],
    "filename": [
      {"type": "placeholder", "name": "assignmentSlug"},
      {"type": "literal", "value": "-"},
      {"type": "placeholder", "name": "sequence", "width": 4},
      {"type": "literal", "value": "."},
      {"type": "placeholder", "name": "originalExtension"}
    ],
    "timezone": "UTC",
    "captureTimeFallback": "uploadedTime",
    "case": "lowercase"
  }
}
```

This produces `city-marathon-0007.jpg`. All the fields shown are required.

| Field | Rules |
| --- | --- |
| `sequenceEndpoint` | Absolute URL, or relative to the validation endpoint |
| `path` | Segments for a folder under `keyPrefix`; may be empty |
| `filename` | Segments for the file name; must include `sequence` |
| `timezone` | IANA name such as `Europe/Rome`, applied to dates in the name |
| `captureTimeFallback` | When a picture has no capture time: `uploadedTime` uses the current time, `reject` stops delivery |
| `case` | `preserve`, `lowercase` or `uppercase`; applies to the whole path and name |

| Placeholder | Needs |
| --- | --- |
| `assignmentSlug`, `assignmentKey` (the `assignmentId`), `originalStem`, `originalExtension` | Nothing |
| `sequence` | `width`, the minimum number of digits |
| `capturedDate`, `capturedTime`, `uploadedDate`, `uploadedTime` | `format`: `yyyy`, `MM`, `dd`, `yyyyMMdd`, `yyyy-MM-dd`, `HH`, `mm`, `ss`, `HHmmss`, `HHmmssSSS` or `HH-mm-ss` |

Capture time comes from the picture's EXIF data and is read as UTC, so set camera clocks to UTC if you name files by it. A policy that produces an unsafe path stops delivery.

## 2. Receive a photo notice

Sent to the newsroom's **photo endpoint** after the picture is in S3.

```json
{
  "assignment_id": "city-marathon",
  "s3_url": "s3://newsroom-pictures/assignments/city-marathon/city-marathon-0007.jpg",
  "original_filename": "IMG_0001.JPG",
  "target_filename": "city-marathon-0007.jpg"
}
```

| Answer | Result |
| --- | --- |
| 2xx | Done. The body is ignored |
| 4xx | Final failure. Colombo stops and signs the camera out |
| 5xx, timeout or redirect | Tried again, up to five attempts within a few minutes |

Your endpoint should:

- check that `s3_url` is in your bucket, under that assignment's prefix;
- **expect repeats.** If your answer is lost, the same notice comes again. Use `s3_url` to import each picture once;
- answer quickly, and leave slow work such as thumbnails to a background job. If you answer before importing, retrying a failed import is your job.

Accept notices for assignments that have just closed, since pictures may still be on their way.

## 3. Give the next number

Sent to `sequenceEndpoint` before a picture is named.

```json
{"assignment_id": "city-marathon"}
```

Answer `200` with a whole number, 1 or higher:

```json
{"sequence": 7}
```

Increase it atomically, so that two pictures arriving together never get the same number. Gaps are fine. Any other answer is retried within the upload's five attempts.

## Checklist

- [ ] A wrong `X-Colombo-API-Key` is refused on every endpoint
- [ ] An unknown or closed key gets 401; an outage gets 5xx
- [ ] Credentials are temporary and limited to one assignment's prefix
- [ ] Two pictures with the same camera file name both arrive
- [ ] The same photo notice sent twice imports one picture
- [ ] A picture sent just before the assignment closes still arrives

## Inside Colombo

How Colombo refreshes credentials, retries, and records failures is described in [Architecture](Architecture#failure-behavior). An operator can set a [master password](Configuration#security-and-operations) to test FTP sign-in without your CMS; those sessions have no S3 credentials, so their pictures cannot be delivered.
