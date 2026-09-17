The image workflow publishes `ghcr.io/mhmdxsadk/snatcher` for Linux AMD64 and
ARM64. The image becomes available after the first successful publishing run.
GHCR stores the image; you run the container on your own server.

Put [compose.yaml](https://github.com/mhmdxsadk/snatcher/blob/main/compose.yaml) in your server's Snatcher directory. Create a
`.env` alongside it:

```dotenv
COBALT=http://your-cobalt-host:9000
API_KEY=replace-with-your-generated-key
```

Use your Cobalt address and generate a key with `openssl rand -hex 32`. If you
already have a Snatcher key configured in your Shortcut, reuse that key.
`COBALT` must be reachable **from the container**: `localhost` refers to Snatcher's
container, not the host. Services in the same Compose network can use
`http://cobalt:9000` instead. Returned Cobalt media URLs must also be reachable
from the phone; Snatcher does not rewrite or serve them.

Start the service:

```sh
docker compose up -d
curl --fail http://127.0.0.1:8080/health
```

The published host port defaults to loopback for a local reverse proxy. For
direct access over your server's Tailscale address, add
`SNATCHER_BIND=YOUR_TAILSCALE_IP` to `.env` and use that address instead of loopback
in the health check. The image defaults to `0.0.0.0:8080` internally; the
standalone binary defaults to `127.0.0.1:8080`. Leave `LISTEN` unset unless you
need to change it. Changing the container port also requires updating the
Compose port mapping.

Set the Shortcut's endpoint to your reachable Snatcher URL plus `/download`,
and send the same key in its `X-API-Key` header. For public access, put Snatcher
behind an HTTPS reverse proxy and keep its origin port private.
Only `COBALT` and `API_KEY` are required. Optional settings in
[.env.example](https://github.com/mhmdxsadk/snatcher/blob/main/.env.example) are commented out: uncomment one in `.env` or add
it to the service's `environment` section only when you want to override its
default. Compose `environment` entries take precedence over `env_file` values.

Update the running image:

```sh
docker compose pull
docker compose up -d
```

`latest` follows successful builds of `main`. To pin a release or commit, set
`SNATCHER_TAG=1.0.0` or `SNATCHER_TAG=sha-<full-commit-sha>` in `.env`, using a tag
that has actually been published.

