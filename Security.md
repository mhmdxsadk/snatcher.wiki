# Shared deployment security

This setup uses a shared API key over HTTPS plus random per-job tokens. It is
for trusted family/friends. There are no individual accounts or per-person quotas.

## Rotate and distribute the key

Generate a new key locally with openssl rand -hex 32, replace SNATCHER_API_KEY in
your private Compose configuration, and recreate Snatcher. Update the Shortcut
before sharing it. Verify the previous key returns 401 and the new one can submit.
Never paste the replacement key into issues, public Shortcut links, or logs.

## Egress firewall on Lisbon

Compose networking alone does not block access to your other services. The
repository's deploy/egress-firewall.sh restricts the br-snatcher bridge on a
Linux host using Docker's iptables backend (including iptables-nft compatibility).
Native Docker nftables, rootless Docker, Docker Desktop, host networking, and
additional container networks are not supported by this recipe.

The rules permit public IPv4 HTTP/HTTPS, DNS to 1.1.1.1, replies to inbound
connections, and Snatcher -> Cobalt TCP 9000. They reject private, Tailscale,
link-local, multicast/reserved destinations, new connections to the Docker host,
and IPv6 from the bridge. DNS changes and HTTP redirects still traverse these
rules. Localhost within a container remains that container, not the host.
This is not a defense against malicious public proxies tunnelling into a separate
trusted network; do not attach these containers to additional networks.

Addresses are fixed in Compose and the script. If 172.30.0.0/24 overlaps your
network, adapt both before deployment. Only one stack may use br-snatcher.
The firewall does not log request URLs, tokens, or packet payloads.

After publishing the updated image, on Lisbon:

```sh
cd /srv/services/snatcher
# First save the previous Compose file and finish active downloads.
docker compose down
sudo install -m 0755 deploy/egress-firewall.sh /usr/local/sbin/snatcher-egress-firewall
sudo install -m 0644 deploy/snatcher-firewall.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now snatcher-firewall.service
docker compose pull
docker compose up -d --no-build
```

Copy deploy/ from the repository if your server only has compose.yaml.
The service is required before Docker starts and reapplies rules on Docker
restart, avoiding an unprotected container-autostart window. If firewall startup
fails it can prevent Docker startup: validate the script successfully on this
host before rebooting. Docker live-restore and firewall managers that flush rules
need separate coordination; never flush these rules while Snatcher is running.

## Verify before sharing

- Check systemctl status snatcher-firewall and iptables -S DOCKER-USER.
- Check iptables -nvL SNATCHER-OUT and iptables -nvL SNATCHER-HOST counters.
- From BOTH containers, test public HTTPS (for example api.ipify.org) and verify a
  known reachable LAN HTTP server, host gateway, Tailscale address, and link-local
  metadata address cannot be contacted. A connection refusal alone is not proof:
  check reject counters increase for a controlled destination.
- Test a public redirect to a controlled internal address and a hostname resolving
  to that address; both must hit the rejection rules.
- Verify Snatcher can still contact Cobalt:9000 and download a video and carousel.
- Repeat after a Docker restart and host reboot. Verify IPv6 egress is unavailable.
- Check docker inspect for memory, swap, CPU and process limits.
- If any of these fail, keep the service private until resolved.

These checks require the actual Linux host; macOS unit tests cannot establish
that its packet filtering is enforced.

## Proxy and log privacy

deploy/Caddyfile.example is a host-Caddy site example. Merge it with your existing
TLS/Cloudflare configuration, replace the hostname, validate with caddy validate,
then reload Caddy. It caps backend connections at 16 (not total incoming client connections).
It removes the entire request URI and request/response headers
from access logs, preserving status, duration, and other operational fields.
Do not enable request-body logging, debug dumps, or log_credentials. Validate with
a request containing fake sig, X-API-Key and X-Job-Token values and search all logs
to confirm those values are absent. Audit Cloudflare/other proxies separately.
Restrict existing log files and remove old sensitive logs according to your policy.

The API caps active file transfers at four with stall/lifetime limits. Resource
limits are shared: a single key holder can still fill the job queue and affect
others. The service does not promise per-person fairness. Delete completed jobs
after saving to reclaim space; otherwise JOB_TTL controls retention.

## Rollback

Stop Snatcher/Cobalt before removing egress protections. Keep other containers
running. To uninstall, disable the firewall unit, remove only its br-snatcher
jumps and SNATCHER-* chains from IPv4 and its bridge REJECT rules from IPv6,
then daemon-reload. Do not flush Docker/host tables or delete DOCKER-USER.

References: [Docker firewall ordering](https://docs.docker.com/engine/network/firewall-iptables/),
[Caddy log filtering](https://caddyserver.com/docs/caddyfile/directives/log).
