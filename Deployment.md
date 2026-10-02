# Deployment

Published Snatcher images support amd64 and arm64. Local builds are optional.

Clone the repository, generate a key with `openssl rand -hex 32`, and replace
GENERATE_ME in compose.yaml. For public sharing, install the firewall in [[Security]] before starting the
services. Then run:

```sh
docker compose pull
docker compose up -d --no-build
curl http://127.0.0.1:8080/health
```

The container includes yt-dlp, Python, Node.js, JavaScript challenge components,
and FFmpeg. It runs as UID 65532, with a read-only root filesystem and a writable
2 GiB tmpfs at /tmp. Temporary storage consumes host memory/swap. Adjust its size
to your server, or mount disk-backed storage writable by UID 65532.

Health only confirms the API is running. Verify submission, polling, and a
complete file download before considering a deployment successful.

The repository uses ghcr.io/zimpatrick/cobalt:staging for the optional Cobalt
fallback. This is the fork tested with Instagram posts and carousels; the official
Cobalt image did not resolve the same posts in our deployment. The staging tag
can change. Record deployed image digests for reproducible rollbacks.

To build Snatcher from source instead, use docker compose build snatcher followed
by docker compose up -d --no-build.

## Updating and rollback

Back up compose.yaml and record the current image digests before updating:

```sh
docker compose images
docker image inspect ghcr.io/mhmdxsadk/snatcher:latest --format '{{json .RepoDigests}}'
docker image inspect ghcr.io/zimpatrick/cobalt:staging --format '{{json .RepoDigests}}'
docker compose pull
docker compose up -d --no-build
docker compose logs --tail=50
```

To roll back, set the relevant Compose image to its recorded repository@sha256
digest and recreate that service with docker compose up -d --no-build.
Wait for active jobs and transfers before recreation: jobs and temporary
downloads are not preserved. Test one video and one carousel after an update.
yt-dlp stays pinned in the Dockerfile; extractor updates require a new image.
No automatic updater is installed.

## Networking

Keep the loopback port binding when using a host reverse proxy or Cloudflare
Tunnel. Use HTTPS for public access. For direct tailnet access, bind the server's
Tailscale IP instead. Configure TRUSTED_PROXIES only for known proxies.
The supplied Compose network uses a stable gateway for a host reverse proxy.
Preserve the public Host and send X-Forwarded-Proto: https from that trusted
proxy; otherwise generated links can have the wrong hostname or scheme.

This is a service for trusted API-key holders. yt-dlp follows URLs and redirects
using the server's network access; it is not an isolated public URL-fetching
sandbox. Do not distribute the API key to untrusted users.

## Storage and restarts

Files expire JOB_TTL after completion (15 minutes by default), and cleanup runs every minute. Jobs
and signed links do not survive process restarts. Normal shutdown removes the
session directory. Recreating the container clears its tmpfs after a crash.
For disk-backed storage, remove abandoned session-* directories only while
Snatcher is stopped. See [[API]] for per-job size limits.

## Migrating an existing deployment

Back up Compose and pull the new images. Remove obsolete session bridge/token
services and patch mounts. Keep the Cobalt service and COBALT_API when using the
fallback; they are required for the photo collections that yt-dlp cannot extract.
Keep SNATCHER_API_KEY, the port mapping, and any applicable rate/proxy settings.
Add the writable /tmp mount from the repository's compose.yaml.

Change submission, polling, and cancellation paths from /v1 to /v2; /v1 returns 404.
Existing Shortcuts must handle 202 responses and poll the job URL before reading
items. The old tunnel endpoint is removed. See [[API]] and [[Shortcut]] for the complete flow.

## YouTube troubleshooting

YouTube may require cookies or proof-of-origin tokens depending on the network
and video. This version does not manage browser sessions or PO-token providers.
No automatic token service is deployed. A working local test does not guarantee
that YouTube accepts the server's egress IP.

The public root response intentionally omits the release version. Find the deployed
release in startup logs. Review [[Privacy]] with anyone receiving the Shortcut.
