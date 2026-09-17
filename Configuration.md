Only `COBALT` and `API_KEY` are required. Leave other settings unset to use their
defaults. For Docker deployments, set values directly in the Compose service
`environment` section. No `.env` file is needed. The standalone executable reads
exported process environment variables; it does not read `.env` automatically.

For example, add `RATE_LIMIT_PER_IP: "40"` under the existing `environment`
section to override that one setting. Numeric limits must be positive integers.

| Setting | Default | Purpose |
| --- | --- | --- |
| `COBALT` | Required | Cobalt API URL reachable from Snatcher |
| `API_KEY` | Required | Shared key sent by the Shortcut in `X-API-Key`; 32–512 printable ASCII characters without spaces |
| `LISTEN` | Docker: `0.0.0.0:8080`; standalone: `127.0.0.1:8080` | Internal listener address and port |
| `RATE_LIMIT_PER_IP` | `20` | Requests replenished per minute for each client IP |
| `RATE_BURST_PER_IP` | `5` | Maximum immediate requests per IP at full allowance |
| `RATE_LIMIT_GLOBAL` | `60` | Authenticated requests replenished per minute across all clients |
| `RATE_BURST_GLOBAL` | `10` | Maximum immediate authenticated requests at full allowance |
| `MAX_CONCURRENT` | `4` | Active resolution requests across all clients |
| `MAX_RATE_CLIENTS` | `10000` | Maximum tracked IP addresses |
| `TRUSTED_PROXIES` | Empty | Proxy CIDRs trusted to supply client IPs through `X-Forwarded-For` |

Generate an API key with `openssl rand -hex 32`. Reuse your existing key if it is
already configured in your Shortcut. Keep the key out of URLs and source control.

Rate allowances refill continuously. At the defaults, an IP starts with five
requests and recovers one every three seconds, up to five. Failed authentication
attempts consume the IP allowance, but not the authenticated global allowance.
Limits return HTTP 429 with `Retry-After`. They apply to resolution requests,
not the media transfers handled by Cobalt. Allowances are held in memory and
reset when Snatcher restarts.

Leave `TRUSTED_PROXIES` unset for direct access. Behind a proxy, use its actual
source CIDRs; Docker proxies may appear at a bridge address rather than loopback.

For direct access over Tailscale, replace `127.0.0.1` in the Compose `ports` entry
with your server's Tailscale IP. The image defaults to `:latest`; change the
Compose `image` value directly if you want to pin a published version.
Changing `LISTEN` to a different container port also requires updating the Compose
port mapping. See [[Deployment]] for networking details.
