Run Snatcher on your server using Docker Compose and a working Cobalt instance.
The image is `ghcr.io/mhmdxsadk/snatcher:latest`, supporting Linux AMD64 and ARM64.
It becomes available after the first successful publishing workflow run.

Copy [compose.yaml](https://github.com/mhmdxsadk/snatcher/blob/main/compose.yaml)
to your server. Edit its `environment` section directly:

```yaml
environment:
  COBALT: "http://your-cobalt-host:9000"
  API_KEY: "CHANGE_ME"
```

Replace `CHANGE_ME` with the output of `openssl rand -hex 32`, or reuse your
existing Shortcut key. No `.env` file is needed. Keep your configured Compose
file private because it contains the key.

`COBALT` must be reachable from the container: `localhost` refers to Snatcher's
container, not the host. Services in the same Compose network can use
`http://cobalt:9000`. Returned Cobalt media URLs must also be reachable from the
phone; Snatcher does not rewrite or serve them.

Start and check the service:

```sh
docker compose up -d
curl --fail http://127.0.0.1:8080/health
```

The host port defaults to loopback. For direct Tailscale access, replace
`127.0.0.1` in the Compose `ports` entry with your server's Tailscale IP, and use
that IP in the health check. For public access, use an HTTPS reverse proxy and
keep the origin port private.

The image listens on `0.0.0.0:8080` internally. Leave `LISTEN` unset unless you
need to change it; changing the container port also requires updating the port
mapping. Only `COBALT` and `API_KEY` are required. Add other settings to
`environment` only when overriding a default; see [[Configuration]].

Point the Shortcut at your reachable Snatcher URL plus `/download`, and send
your key in the `X-API-Key` header.

Update the service:

```sh
docker compose pull
docker compose up -d
```

`latest` follows successful builds of `main`. To pin a published version, replace
`:latest` directly in the Compose `image` value with `:1.0.0` or
`:sha-<full-commit-sha>`, using a tag that has actually been published.
