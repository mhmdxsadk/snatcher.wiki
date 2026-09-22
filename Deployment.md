# Deployment

These instructions describe the yt-dlp implementation in the source tree.
Build it locally until an image containing these changes has been published.

Clone the repository, generate a key with `openssl rand -hex 32`, and replace
GENERATE_ME in compose.yaml. Then run:

```sh
docker compose up -d --build
curl http://127.0.0.1:8080/health
```

The container includes yt-dlp, Python, Node.js, JavaScript challenge components,
and FFmpeg. It runs as UID 65532, with a read-only root filesystem and a writable
2 GiB tmpfs at /tmp. Temporary storage consumes host memory/swap. Adjust its size
to your server, or mount disk-backed storage writable by UID 65532.

Health only confirms the API is running. Verify submission, polling, and a
complete file download before considering a deployment successful.

## Networking

Keep the loopback port binding when using a host reverse proxy or Cloudflare
Tunnel. Use HTTPS for public access. For direct tailnet access, bind the server's
Tailscale IP instead. Configure TRUSTED_PROXIES only for known proxies.

This is a service for trusted API-key holders. yt-dlp follows URLs and redirects
using the server's network access; it is not an isolated public URL-fetching
sandbox. Do not distribute the API key to untrusted users.

## Storage and restarts

Files expire one hour after completion, and cleanup runs every minute. Jobs
and signed links do not survive process restarts. Normal shutdown removes the
session directory. Recreating the container clears its tmpfs after a crash.
For disk-backed storage, remove abandoned session-* directories only while
Snatcher is stopped. See [[API]] for per-job size limits.

## Migrating an existing deployment

Back up Compose, build the new image, remove the old upstream service,
session bridge, token service, patch mounts, and backend-selector variables.
Keep SNATCHER_API_KEY, the port mapping, and any applicable rate/proxy settings.
Add the writable /tmp mount from the repository's compose.yaml.

Existing Shortcuts must handle 202 responses and poll the job URL before reading
items. The old tunnel endpoint is removed. See [[API]] for the complete flow.

## YouTube troubleshooting

YouTube may require cookies or proof-of-origin tokens depending on the network
and video. This version does not manage browser sessions or PO-token providers.
No automatic token service is deployed. A working local test does not guarantee
that YouTube accepts the server's egress IP.
