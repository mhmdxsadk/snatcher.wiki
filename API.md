# API

Submission requires an `X-API-Key` header. Polling, cancellation, and deletion
also require the job-specific `X-Job-Token` header. GET /health returns
`{"status":"ok"}`; GET / returns service name and API version.
These two endpoints require no authentication.

Send a JSON request to `POST /v2/snatch`:

```sh
curl http://127.0.0.1:8080/v2/snatch \
  -H 'X-API-Key: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  --data '{"url":"https://www.youtube.com/watch?v=slo3U8QI6jU","quality":"1080"}'
```

This returns **202 Accepted**, a `Location` header pointing to
`/v2/jobs/{id}`, and a body like:

```json
{"id":"...","status":"queued","token":"..."}
```

Save token from the submission response. It is returned only at submission.
Poll the Location URL with the same API key and X-Job-Token **every five seconds**. The status
is `queued`, `running`, `completed`, `failed`, or `cancelled`. A completed
response includes:

```json
{
  "id": "...",
  "status": "completed",
  "filename": "Example [id].mp4",
  "expiresAt": "...",
  "items": [{
    "url": "https://snatcher.example/download/...?exp=...&sig=...",
    "filename": "Example [id].mp4",
    "type": "video"
  }]
}
```

The Location header is relative to your Snatcher origin; completed item URLs are absolute. Download links carry their
own signature and require no API key; they support GET, HEAD, and byte ranges.
Treat the links as credentials. Files expire JOB_TTL after completion (15 minutes by default). Queued and running jobs have no expiry
until they reach a terminal status.
To cancel a queued or running job, POST to `/v2/jobs/{id}/cancel` with both headers.

**Update existing Shortcuts to poll before reading `items`.**

| Option | Values | Default |
| --- | --- | --- |
| quality | 720, 1080, 1440, 2160, max | 1080 |
| mode | auto, audio, mute | auto |
| audioFormat | mp3, best | mp3 |

yt-dlp is tried first. Collections and failed extractions use Cobalt when
configured. A job can return up to 20 items; an unrecoverable failure of any item
fails the entire job. General playlists are not guaranteed to work through Cobalt.

Video output is normalized to H.264 (yuv420p) in MP4, with AAC audio when present.
Mute mode removes audio during conversion. Audio mode supports MP3 or the source's
best audio format. Photos retain their supported image format.

Signed downloads have a separate global limit of four concurrent transfers.
Additional requests receive 429 with Retry-After. Each transfer has a 30-second
write-stall timeout and ends no later than 15 minutes after starting or the signed
link's expiry, whichever comes first. Byte-range requests can resume interrupted
downloads while the job and link remain valid.

One job runs at a time, with eight waiting slots and at most 32 retained jobs.
Each running job has a 15-minute deadline. yt-dlp source files are limited
to 512 MiB when their size is known; Cobalt downloads share the 1 GiB job budget; a watchdog cancels jobs whose working
directory exceeds 1 GiB (checked once per second, so overshoot is possible).
STORAGE_LIMIT_BYTES bounds retained files plus a 1 GiB reservation for the next
job. Insufficient capacity rejects submissions with 503 (storage_full), or fails
a previously queued job when it reaches the worker. The default budget is 1792 MiB
inside the 2 GiB Compose tmpfs. Expired directories are cleaned every minute, including during downloads.
Jobs and links do not survive process restarts. Normal shutdown removes the
process's files; after a crash, recreating the container clears its tmpfs.
Disk-backed deployments must clean abandoned `session-*` directories while
Snatcher is stopped.


## Errors and validation

The request body is limited to 16 KiB. Unknown fields, invalid options, multiple
JSON values, non-HTTP(S) URLs, and URLs containing credentials are rejected.
All option values are strings.

HTTP errors use `{"status":"error","error":{"code":"...","message":"..."}}`.
Authentication failures return 401. Rate, concurrency, and queue limits return
429 with Retry-After. Missing or expired jobs return 404.

A job that fails after submission is still retrieved with HTTP 200, with
`status: "failed"` and a string `error` field. Check job status before accessing
items; display that error and stop polling on failed or cancelled jobs.

See [[Shortcut]] for the Apple Shortcuts action sequence and migration from /v1.


## Job privacy and deletion

Tokens are independent random secrets, not derived from the shared API key.
A missing/wrong token or an unknown/expired job returns 404. The shared key alone
does not authorize a known job. Losing the token means the job cannot be managed;
it still expires automatically. Never put tokens in query strings or logs.

DELETE /v2/jobs/{id} with both headers removes a terminal job and its files,
returning 204. Active jobs return 409 (job_active); cancel and wait for them to
stop before deleting. Delete only after every item has been saved successfully.
Deletion invalidates new download requests; already-open transfers may continue
until completion or their deadline.

Download signatures use the job token, so knowing the group API key cannot forge
another job's signed links. Anyone receiving an existing signed URL can still use
that URL before expiry. Send job tokens only to your Snatcher API.
