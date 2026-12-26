# CMS recipes

Ways to meet the [CMS contract](CMS-Integration). None is preferred: pick the one closest to your setup.

| Your situation | Recipe |
| --- | --- |
| You can add code to your CMS | [Build it in](#build-it-in), in any language |
| You run WordPress | [WordPress plugin](#wordpress-plugin) |
| You can't change your CMS, but it has an API | [Small adapter beside the CMS](#small-adapter-beside-the-cms) |

All of them need the same [storage setup](#storage-setup) and are [connected](#connect-and-test) the same way. The code here is a starting point: read it and adapt it before production.

## Storage setup

1. Create a private S3 bucket for incoming pictures.
2. Create an IAM role for uploads that allows `s3:PutObject` on `arn:aws:s3:::YOUR_BUCKET/assignments/*`. Its trust policy should name only your CMS's own AWS identity.
3. Allow your CMS's identity to call `sts:AssumeRole` on that role, and `s3:GetObject` on the same path so it can import pictures.

When a key is validated, the CMS assumes the role with a session policy limited to one assignment's folder. Colombo never holds permanent credentials. Deleting or archiving old originals is up to you; an S3 lifecycle rule can do it.

## Build it in

The steps are the same in any language.

**Data.** For each assignment, store a hash of its key and a counter. For each imported picture, store its `s3_url` with a unique constraint.

**Issue a key.** Photographers type it with a camera's buttons, so use digits: 12 random ones from a cryptographic generator. Show it once and store only a keyed hash (HMAC-SHA256 with a server secret). To give each photographer or camera a lasting key instead, store it on them and look up their current assignment when validating.

**Validate:**

```text
if X-Colombo-API-Key is wrong         → 401
assignment = find by HMAC(key)
if none, or its key is closed         → 401
credentials = STS AssumeRole, limited to PutObject on assignments/ID/*
if AWS fails                          → 503
→ 200 with assignment ID, credentials, bucket, prefix, naming policy
```

**Next number:** one atomic statement, such as `UPDATE … SET n = n + 1 … RETURNING n`.

**Photo notice:**

```text
if X-Colombo-API-Key is wrong         → 401
if s3_url is outside the assignment   → 400
if s3_url is already imported         → 200
save an import job                    → 200, or 503 if it could not be saved
```

The job copies the picture from S3 into your media library and attaches it to the assignment.

## WordPress plugin

Here an assignment is a post, and pictures become media attached to it. It needs PHP 8.2 or newer, Composer, and pretty permalinks.

Save this as `wp-content/plugins/colombo-cms/colombo-cms.php`:

```php
<?php
/**
 * Plugin Name: Colombo
 * Description: Receive pictures from photographers' cameras.
 */
require __DIR__ . '/vendor/autoload.php';

function colombo_aws(string $service) {
    $class = "Aws\\{$service}\\{$service}Client";
    return new $class(['region' => COLOMBO_REGION, 'version' => 'latest']);
}

function colombo_hash(string $key): string {
    return hash_hmac('sha256', $key, wp_salt());
}

function colombo_prefix(int $post_id): string {
    return "assignments/$post_id/";
}

add_action('rest_api_init', function () {
    foreach (['validate', 'sequence', 'photo'] as $route) {
        register_rest_route('colombo/v1', "/$route", [
            'methods'             => 'POST',
            'callback'            => "colombo_$route",
            'permission_callback' => fn($request) =>
                hash_equals(COLOMBO_API_KEY, (string) $request->get_header('x_colombo_api_key')),
        ]);
    }
});

// 1. Which assignment does this key open, and where may its pictures go?
function colombo_validate(WP_REST_Request $request) {
    $posts = get_posts([
        'post_type'   => 'any',
        'post_status' => 'any',
        'numberposts' => 1,
        'meta_key'    => '_colombo_key',
        'meta_value'  => colombo_hash((string) $request['key']),
    ]);
    if (!$posts) {
        return new WP_Error('denied', 'Invalid key', ['status' => 401]);
    }
    $id = $posts[0]->ID;
    try {
        $credentials = colombo_aws('Sts')->assumeRole([
            'RoleArn'         => COLOMBO_ROLE_ARN,
            'RoleSessionName' => "colombo-$id",
            'DurationSeconds' => 3600,
            'Policy'          => wp_json_encode([
                'Version'   => '2012-10-17',
                'Statement' => [[
                    'Effect'   => 'Allow',
                    'Action'   => 's3:PutObject',
                    'Resource' => 'arn:aws:s3:::' . COLOMBO_BUCKET . '/' . colombo_prefix($id) . '*',
                ]],
            ]),
        ])['Credentials'];
    } catch (Throwable $error) {
        error_log('Colombo credentials: ' . $error->getMessage());
        return new WP_Error('unavailable', 'Try again', ['status' => 503]);
    }
    return [
        'assignmentId' => (string) $id,
        'upload'       => [
            'accessKeyId'      => $credentials['AccessKeyId'],
            'secretAccessKey'  => $credentials['SecretAccessKey'],
            'sessionToken'     => $credentials['SessionToken'],
            'expiresAt'        => $credentials['Expiration']->format(DATE_ATOM),
            'region'           => COLOMBO_REGION,
            'bucket'           => COLOMBO_BUCKET,
            'keyPrefix'        => colombo_prefix($id),
            'sequenceEndpoint' => 'sequence',
            'namingPolicy'     => [
                'version'             => 1,
                'assignmentSlug'      => "assignment-$id",
                'path'                => [],
                'filename'            => [
                    ['type' => 'placeholder', 'name' => 'originalStem'],
                    ['type' => 'literal', 'value' => '-'],
                    ['type' => 'placeholder', 'name' => 'sequence', 'width' => 4],
                    ['type' => 'literal', 'value' => '.'],
                    ['type' => 'placeholder', 'name' => 'originalExtension'],
                ],
                'timezone'            => 'UTC',
                'captureTimeFallback' => 'uploadedTime',
                'case'                => 'preserve',
            ],
        ],
    ];
}

// 2. The next number for this assignment. One UPDATE, so two pictures never share one.
function colombo_sequence(WP_REST_Request $request) {
    global $wpdb;
    $updated = $wpdb->query($wpdb->prepare(
        "UPDATE $wpdb->postmeta SET meta_value = LAST_INSERT_ID(meta_value + 1)
         WHERE post_id = %d AND meta_key = '_colombo_sequence'",
        (int) $request['assignment_id']
    ));
    if (!$updated) {
        return new WP_Error('unknown', 'Unknown assignment', ['status' => 404]);
    }
    return ['sequence' => (int) $wpdb->get_var('SELECT LAST_INSERT_ID()')];
}

// 3. A picture is in S3. Answer quickly and import it in the background.
function colombo_photo(WP_REST_Request $request) {
    $id     = (int) $request['assignment_id'];
    $s3_url = (string) $request['s3_url'];
    if (!get_post($id) || !str_starts_with($s3_url, 's3://' . COLOMBO_BUCKET . '/' . colombo_prefix($id))) {
        return new WP_Error('rejected', 'Unknown assignment or location', ['status' => 400]);
    }
    // One database row per picture, so a burst from the camera cannot lose any.
    $saved = add_post_meta($id, '_colombo_pending', $s3_url);
    return $saved ? ['ok' => true] : new WP_Error('unavailable', 'Try again', ['status' => 503]);
}

add_filter('cron_schedules', function ($schedules) {
    $schedules['colombo_minute'] = ['interval' => 60, 'display' => 'Every minute'];
    return $schedules;
});

add_action('init', function () {
    if (!wp_next_scheduled('colombo_import')) {
        wp_schedule_event(time(), 'colombo_minute', 'colombo_import');
    }
});

register_deactivation_hook(__FILE__, fn() => wp_clear_scheduled_hook('colombo_import'));

add_action('colombo_import', function () {
    global $wpdb;
    // Only one import at a time.
    if (!$wpdb->get_var("SELECT GET_LOCK('colombo_import', 0)")) {
        return;
    }
    require_once ABSPATH . 'wp-admin/includes/file.php';
    require_once ABSPATH . 'wp-admin/includes/media.php';
    require_once ABSPATH . 'wp-admin/includes/image.php';

    $pending = $wpdb->get_results(
        "SELECT post_id, meta_value FROM $wpdb->postmeta WHERE meta_key = '_colombo_pending' ORDER BY meta_id"
    );
    foreach ($pending as $row) {
        try {
            colombo_import_one((int) $row->post_id, $row->meta_value);
            delete_post_meta($row->post_id, '_colombo_pending', $row->meta_value);
        } catch (Throwable $error) {
            // Still pending, so the next run tries again.
            error_log("Colombo import of $row->meta_value: " . $error->getMessage());
        }
    }
    $wpdb->query("SELECT RELEASE_LOCK('colombo_import')");
});

function colombo_import_one(int $id, string $s3_url): void {
    // Colombo may report the same picture twice; import it once.
    if (get_posts(['post_type' => 'attachment', 'post_status' => 'any', 'meta_key' => '_colombo_s3_url', 'meta_value' => $s3_url])) {
        return;
    }
    $file = wp_tempnam();
    try {
        colombo_aws('S3')->getObject([
            'Bucket' => COLOMBO_BUCKET,
            'Key'    => substr($s3_url, strlen('s3://' . COLOMBO_BUCKET . '/')),
            'SaveAs' => $file,
        ]);
        $media = media_handle_sideload(['name' => basename($s3_url), 'tmp_name' => $file], $id);
        if (is_wp_error($media)) {
            // WordPress refused the file, for example a type it does not allow. Keep a record and move on.
            add_post_meta($id, '_colombo_refused', $s3_url);
            error_log("Colombo: WordPress refused $s3_url: " . $media->get_error_message());
            return;
        }
        update_post_meta($media, '_colombo_s3_url', $s3_url);
    } finally {
        if (file_exists($file)) {
            unlink($file);
        }
    }
}

if (defined('WP_CLI') && WP_CLI) {
    // wp colombo open 123: let cameras send to post 123. Prints a new key, once.
    WP_CLI::add_command('colombo open', function ($args) {
        $id = (int) $args[0];
        get_post($id) || WP_CLI::error('No such post');
        $key = '';
        while (strlen($key) < 12) {
            $key .= random_int(0, 9);
        }
        update_post_meta($id, '_colombo_key', colombo_hash($key));
        add_post_meta($id, '_colombo_sequence', 0, true);
        WP_CLI::log($key);
    });
    // wp colombo close 123: stop accepting the key.
    WP_CLI::add_command('colombo close', function ($args) {
        delete_post_meta((int) $args[0], '_colombo_key');
        WP_CLI::success('Closed');
    });
}
```

In that folder, install the AWS SDK. If you run Composer on another machine, first pin your site's PHP version, or the plugin may refuse to load:

```bash
composer init --no-interaction --name=newsroom/colombo-cms
```

```bash
composer config platform.php 8.3.0
```

```bash
composer require aws/aws-sdk-php
```

Add this to `wp-config.php`, and give the site AWS credentials through an instance role or [the SDK's usual sources](https://docs.aws.amazon.com/sdk-for-php/v3/developer-guide/guide_credentials.html):

```php
define('COLOMBO_API_KEY', 'from tenants-cli');
define('COLOMBO_BUCKET', 'newsroom-pictures');
define('COLOMBO_REGION', 'us-east-1');
define('COLOMBO_ROLE_ARN', 'arn:aws:iam::123456789012:role/colombo-upload');
```

Activate the plugin, then open a post for pictures. This prints the key for the camera:

```bash
wp colombo open 123
```

`wp colombo close 123` stops it. Good to know:

- Endpoints: `https://example.com/wp-json/colombo/v1/validate` and `https://example.com/wp-json/colombo/v1/photo`.
- Imports run on WP-Cron, which waits for a site visit. For pictures to appear promptly, run it from [a system cron](https://developer.wordpress.org/plugins/cron/hooking-wp-cron-into-the-system-task-scheduler/) every minute.
- WordPress refuses file types it does not allow, including most RAW formats, so send JPEG. Refused pictures stay in S3 and are listed in the post's `_colombo_refused` field.
- If a security plugin or firewall restricts the REST API, allow `/wp-json/colombo/`.

## Small adapter beside the CMS

For a hosted or headless CMS you cannot extend, run a small service between Colombo and the CMS's own API. This one uses Python, SQLite and `boto3`. It keeps the keys and counters, and gives the CMS a one-hour link to each picture.

Save as `adapter.py`. The request inside `photo()` is the part to change for your CMS:

```python
import hashlib, hmac, json, os, secrets, sqlite3, sys, urllib.request
from contextlib import closing
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

import boto3
from botocore.config import Config

API_KEY = os.environ["COLOMBO_API_KEY"]
BUCKET = os.environ["COLOMBO_BUCKET"]
REGION = os.environ["COLOMBO_REGION"]
ROLE_ARN = os.environ["COLOMBO_ROLE_ARN"]
CMS_IMPORT_URL = os.environ["CMS_IMPORT_URL"]
CMS_TOKEN = os.environ["CMS_TOKEN"]
DATABASE = os.environ.get("DATABASE", "adapter.db")

NAMING = {
    "version": 1,
    "path": [],
    "filename": [
        {"type": "placeholder", "name": "originalStem"},
        {"type": "literal", "value": "-"},
        {"type": "placeholder", "name": "sequence", "width": 4},
        {"type": "literal", "value": "."},
        {"type": "placeholder", "name": "originalExtension"},
    ],
    "timezone": "UTC",
    "captureTimeFallback": "uploadedTime",
    "case": "preserve",
}


def query(sql, *args):
    with closing(sqlite3.connect(DATABASE, timeout=10)) as db, db:
        return db.execute(sql, args).fetchall()


def key_hash(key):
    return hmac.new(API_KEY.encode(), key.encode(), hashlib.sha256).hexdigest()


def prefix(assignment):
    return f"assignments/{assignment}/"


def validate(body):
    rows = query("SELECT id FROM assignments WHERE key_hash = ?", key_hash(str(body["key"])))
    if not rows:
        return 401, {}
    assignment = rows[0][0]
    policy = {
        "Version": "2012-10-17",
        "Statement": [{
            "Effect": "Allow",
            "Action": "s3:PutObject",
            "Resource": f"arn:aws:s3:::{BUCKET}/{prefix(assignment)}*",
        }],
    }
    issued = boto3.client("sts", region_name=REGION).assume_role(
        RoleArn=ROLE_ARN, RoleSessionName="colombo", DurationSeconds=3600, Policy=json.dumps(policy)
    )["Credentials"]
    return 200, {
        "assignmentId": assignment,
        "upload": {
            "accessKeyId": issued["AccessKeyId"],
            "secretAccessKey": issued["SecretAccessKey"],
            "sessionToken": issued["SessionToken"],
            "expiresAt": issued["Expiration"].isoformat(),
            "region": REGION,
            "bucket": BUCKET,
            "keyPrefix": prefix(assignment),
            "sequenceEndpoint": "/sequence",
            "namingPolicy": {**NAMING, "assignmentSlug": assignment},
        },
    }


def sequence(body):
    rows = query(
        "UPDATE assignments SET sequence = sequence + 1 WHERE id = ? RETURNING sequence",
        body["assignment_id"],
    )
    return (200, {"sequence": rows[0][0]}) if rows else (404, {})


def photo(body):
    assignment, s3_url = body["assignment_id"], body["s3_url"]
    root = f"s3://{BUCKET}/"
    if not s3_url.startswith(root + prefix(assignment)):
        return 400, {}
    if query("SELECT 1 FROM photos WHERE s3_url = ?", s3_url):
        return 200, {}
    s3 = boto3.client("s3", region_name=REGION, config=Config(signature_version="s3v4"))
    link = s3.generate_presigned_url(
        "get_object", Params={"Bucket": BUCKET, "Key": s3_url.removeprefix(root)}, ExpiresIn=3600
    )
    # Change this request to whatever your CMS's own API expects.
    request = urllib.request.Request(
        CMS_IMPORT_URL,
        json.dumps({"assignment": assignment, "url": link, "filename": body["original_filename"]}).encode(),
        {"Content-Type": "application/json", "Authorization": f"Bearer {CMS_TOKEN}"},
    )
    urllib.request.urlopen(request, timeout=20).close()
    query("INSERT OR IGNORE INTO photos VALUES (?)", s3_url)
    return 200, {}


ROUTES = {"/validate": validate, "/sequence": sequence, "/photo": photo}


class Handler(BaseHTTPRequestHandler):
    def do_POST(self):
        body = self.rfile.read(int(self.headers.get("Content-Length", 0)))
        if not hmac.compare_digest(self.headers.get("X-Colombo-API-Key", "").encode(), API_KEY.encode()):
            status, reply = 401, {}
        elif self.path not in ROUTES:
            status, reply = 404, {}
        else:
            try:
                status, reply = ROUTES[self.path](json.loads(body))
            except Exception as error:  # 503 makes Colombo try again
                print(f"{self.path}: {type(error).__name__}", file=sys.stderr)
                status, reply = 503, {}
        data = json.dumps(reply).encode()
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)


query("CREATE TABLE IF NOT EXISTS assignments (id TEXT PRIMARY KEY, key_hash TEXT UNIQUE, sequence INTEGER DEFAULT 0)")
query("CREATE TABLE IF NOT EXISTS photos (s3_url TEXT PRIMARY KEY)")

if sys.argv[1:2] == ["open"]:  # python adapter.py open city-marathon
    key = f"{secrets.randbelow(10**12):012}"
    query(
        "INSERT INTO assignments (id, key_hash) VALUES (?, ?) ON CONFLICT (id) DO UPDATE SET key_hash = excluded.key_hash",
        sys.argv[2], key_hash(key),
    )
    print(key)
elif sys.argv[1:2] == ["close"]:  # python adapter.py close city-marathon
    query("UPDATE assignments SET key_hash = NULL WHERE id = ?", sys.argv[2])
else:
    ThreadingHTTPServer(("0.0.0.0", 8000), Handler).serve_forever()
```

Set `COLOMBO_API_KEY`, `COLOMBO_BUCKET`, `COLOMBO_REGION`, `COLOMBO_ROLE_ARN`, `CMS_IMPORT_URL` and `CMS_TOKEN`, plus `DATABASE` for a path on persistent storage. Then:

```bash
pip install boto3
```

```bash
python adapter.py open city-marathon
```

```bash
python adapter.py
```

It listens on port 8000. Put it behind HTTPS. The endpoints are `/validate` and `/photo`. Good to know:

- The CMS must finish within 20 seconds, or at least accept the job. If it fails, the adapter answers 503 and Colombo tries again.
- If the CMS imports a picture but its answer is lost, it will receive that picture again, so make its import ignore repeats if you can.

## Connect and test

1. [Register the newsroom](Tenant-Management) with `tenants-cli`. Enter the validation and photo endpoints, and copy the API key it prints into your CMS. If the CMS needs the key before it has URLs, register first and update them later.
2. Issue a key for a test assignment.
3. Check the CMS alone:

   ```bash
   curl -i https://cms.example.com/validate -H 'X-Colombo-API-Key: YOUR_API_KEY' -H 'Content-Type: application/json' -d '{"key":"482913370021"}'
   ```

4. Send a picture through Colombo, the way a camera would:

   ```bash
   curl -T photo.jpg --user USERNAME:482913370021 ftp://colombo.example.com:2121/
   ```

5. Send the same file again. The assignment should now have two pictures.
6. Work through the [contract checklist](CMS-Integration#checklist), then [set up a camera](Camera-Setup).
