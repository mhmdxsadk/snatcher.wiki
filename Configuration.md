# Configuration

Only `SNATCHER_API_KEY` is required. Set environment variables in Compose, or
export them before running the binary; Snatcher does not load .env automatically.

| Variable | Default | Purpose |
| --- | --- | --- |
| SNATCHER_API_KEY | Required | 32–512 printable non-space ASCII characters |
| LISTEN | 127.0.0.1:8080 | Listen address; the image sets 0.0.0.0:8080 |
| COBALT_API | Empty | Optional self-hosted Cobalt fallback endpoint |
| COBALT_API_KEY | Empty | Optional Cobalt API key; sent only to its API endpoint |
| JOB_TTL | 15m | Retention after terminal status; duration from 1m through 24h |
| STORAGE_LIMIT_BYTES | 1879048192 | Aggregate storage budget; minimum 1073741824 bytes |
| DOWNLOAD_DIR | /tmp/snatcher-downloads | Writable temporary parent directory |
| RATE_LIMIT_PER_IP | 20 | Requests replenished per minute per IP |
| RATE_BURST_PER_IP | 5 | Immediate per-IP allowance |
| RATE_LIMIT_GLOBAL | 60 | Requests replenished per minute globally |
| RATE_BURST_GLOBAL | 10 | Immediate global allowance |
| MAX_CONCURRENT | 4 | Concurrent API requests, not download workers |
| MAX_RATE_CLIENTS | 10000 | Maximum tracked client IPs |
| TRUSTED_PROXIES | Empty | Comma-separated proxy CIDRs; /0 is rejected |

Submission and cancellation use the configurable API rate limits. Authenticated
GET/HEAD job polling uses separate limits: 720 requests/minute per IP (burst 64)
and 1440/minute globally (burst 128). MAX_CONCURRENT applies to both categories
of API requests. Poll every five seconds and respect Retry-After on 429 responses.
Signed file transfers have their own fixed limit of four concurrent transfers,
a 30-second write-stall timeout, and a maximum 15-minute transfer lifetime
bounded by link expiry. They do not consume the API token buckets.

The download worker runs one job at a time with eight waiting slots and at most
32 retained jobs. These limits are currently fixed in code; see [[API]] for
timeouts, expiry, and file-size limits.

Set TRUSTED_PROXIES only to your actual proxies so forwarded addresses cannot
be used to evade per-IP limits.

yt-dlp is the primary engine. Set COBALT_API to enable the fallback for collections
and failed primary downloads; leave it unset to run without Cobalt. The repository
Compose file enables the fallback.

The supplied network uses bridge br-snatcher, subnet 172.30.0.0/24, gateway
172.30.0.1, Snatcher 172.30.0.2, and Cobalt 172.30.0.3. These values must match
deploy/egress-firewall.sh. Do not change one without the other. TRUSTED_PROXIES
matches the host reverse proxy at the gateway. Preserve public Host and set
X-Forwarded-Proto from the trusted proxy for correct HTTPS download links.

Compose limits Snatcher to 2 CPUs, 3 GiB memory, and 256 processes; Cobalt to
1 CPU, 1 GiB memory, and 128 processes. memswap_limit equals mem_limit so the
containers have no additional swap allowance on supported Linux hosts. tmpfs
counts toward memory usage. Confirm enforcement with docker inspect on deployment.
Both services use bounded local Docker logs and public DNS at 1.1.1.1.
See [[Security]] before starting a shared public deployment.
