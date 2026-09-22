# API

All job endpoints require an `X-API-Key` header. GET /health returns
`{"status":"ok"}`; GET / returns service name, release and API version.
These two endpoints require no authentication.

Send a JSON request to `POST /v1/snatch`:

```sh
curl http://127.0.0.1:8080/v1/snatch \
  -H 'X-API-Key: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  --data '{"url":"https://www.youtube.com/watch?v=slo3U8QI6jU","quality":"1080"}'
```

This returns **202 Accepted**, a `Location` header pointing to
`/v1/jobs/{id}`, and a body like:

```json
{"id":"...","status":"queued"}
```

Poll the Location URL with the same API key **every five seconds**. The status
is `queued`, `running`, `completed`, `failed`, or `cancelled`. A completed
response includes:

```json
{
  "id": "...",
  "status": "completed",
  "filename": "Example [id].mp4",
  "expiresAt": "...",
  "items": [{
    "url": "/download/...?exp=...&sig=...",
    "filename": "Example [id].mp4",
    "type": "video"
  }]
}
```

Resolve relative URLs against your Snatcher origin. Download links carry their
own signature and require no API key; they support GET, HEAD, and byte ranges.
Treat the links as credentials. Files expire one hour after completion. Queued and running jobs have no expiry
until they reach a terminal status.
To cancel a queued or running job, POST to `/v1/jobs/{id}/cancel` with your key.

**Update existing Shortcuts to poll before reading `items`.**

| Option | Values | Default |
| --- | --- | --- |
| quality | 720, 1080, 1440, 2160, max | 1080 |
| mode | auto, audio, mute | auto |
| audioFormat | mp3, best | mp3 |

The first version downloads one media item per job. Playlists are limited to
their first item; photo galleries are not supported. Video codecs and containers
depend on the source; MP4/H.264 is not guaranteed. Mute mode selects a video-only
format and fails if none exists.

One job runs at a time, with eight waiting slots and at most 32 retained jobs.
Each running job has a 15-minute deadline. Individual source files are limited
to 512 MiB when their size is known; a watchdog cancels jobs whose working
directory exceeds 1 GiB (checked once per second, so overshoot is possible).
The Compose tmpfs limit is the aggregate storage ceiling. Full storage produces
a failed job. Expired directories are cleaned every minute, including during downloads.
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
