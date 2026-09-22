# Configuration

Only `SNATCHER_API_KEY` is required. Set environment variables in Compose, or
export them before running the binary; Snatcher does not load .env automatically.

| Variable | Default | Purpose |
| --- | --- | --- |
| SNATCHER_API_KEY | Required | 32–512 printable non-space ASCII characters |
| LISTEN | 127.0.0.1:8080 | Listen address; the image sets 0.0.0.0:8080 |
| DOWNLOAD_DIR | /tmp/snatcher-downloads | Writable temporary parent directory |
| RATE_LIMIT_PER_IP | 20 | Requests replenished per minute per IP |
| RATE_BURST_PER_IP | 5 | Immediate per-IP allowance |
| RATE_LIMIT_GLOBAL | 60 | Requests replenished per minute globally |
| RATE_BURST_GLOBAL | 10 | Immediate global allowance |
| MAX_CONCURRENT | 4 | Concurrent API requests, not download workers |
| MAX_RATE_CLIENTS | 10000 | Maximum tracked client IPs |
| TRUSTED_PROXIES | Empty | Comma-separated proxy CIDRs; /0 is rejected |

Submission, status polling, and cancellation share the API limits. Poll every
five seconds and respect Retry-After on 429 responses. Signed file transfers
do not consume these API request limits.

The download worker runs one job at a time with eight waiting slots and at most
32 retained jobs. These limits are currently fixed in code; see [[API]] for
timeouts, expiry, and file-size limits.

Set TRUSTED_PROXIES only to your actual proxies so forwarded addresses cannot
be used to evade per-IP limits.

The only download engine is yt-dlp. Backend-selection and upstream-API
environment variables have been removed.
