Run Snatcher on your server using Docker Compose and a working Cobalt instance.
The image is `ghcr.io/mhmdxsadk/snatcher:latest`, supporting Linux AMD64 and ARM64.

Copy [compose.yaml](https://github.com/mhmdxsadk/snatcher/blob/main/compose.yaml)
to your server. Edit its `environment` section directly:

```yaml
environment:
  COBALT: "http://your-cobalt-host:9000"
  API_KEY: "CHANGE_ME"
```

Replace `http://your-cobalt-host:9000` with your actual Cobalt API address.
Replace `CHANGE_ME` with the output of `openssl rand -hex 32`, or reuse your
existing Shortcut key. No `.env` file is needed. Keep your configured Compose
file private because it contains the key.

`COBALT` must be reachable from the container: `localhost` refers to Snatcher's
container, not the host. Services in the same Compose network can use
`http://cobalt:9000`. Returned Cobalt media URLs must also be reachable from the
phone; Snatcher does not rewrite or serve them.

From the directory containing `compose.yaml`, start and check the service:

```sh
docker compose up -d
curl --fail http://127.0.0.1:8080/health
```

A successful health check returns `{"status":"ok"}`. It confirms Snatcher is
running, not that Cobalt is reachable.

The host port defaults to loopback; it is not reachable directly from your phone.
For direct Tailscale access, replace
`127.0.0.1` in the Compose `ports` entry with your server's Tailscale IP, and use
that IP in the health check. The phone must also be connected to your tailnet.
For public access, use an HTTPS reverse proxy and keep the origin port private.
Cobalt media links must use an address reachable by those same users; exposing
Snatcher alone does not make a private Cobalt download URL public.

The image listens on `0.0.0.0:8080` internally. Leave `LISTEN` unset unless you
need to change it; changing the container port also requires updating the port
mapping. Only `COBALT` and `API_KEY` are required. Add other settings to
`environment` only when overriding a default; see [[Configuration]].

Point the Shortcut at your reachable Snatcher URL plus `/download`, and send
your key in the `X-API-Key` header. Follow [[API]] for the POST body and response
handling. Download a real item and check playback to verify the complete setup.

Update the service:

```sh
docker compose pull
docker compose up -d
```

If a pull reports an access error, check the package visibility or registry
authentication; see [[Development]].

`latest` follows successful builds of `main`. To pin a published version, replace
`:latest` directly in the Compose `image` value with `:1.0.0` or
`:sha-<full-commit-sha>`, using a tag that has actually been published.
