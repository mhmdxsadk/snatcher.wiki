# Privacy

Snatcher downloads the links you submit on the operator's server and temporarily
stores the resulting media. It is intended for a small group of trusted users,
not anonymous public access.

- The operator and anyone administering the host can access downloaded files.
- Files and job records normally expire 15 minutes after completion, failure, or
  cancellation; the operator can change JOB_TTL. Cleanup runs every minute.
- An optional delete request removes completed files early. Copies saved on your
  device are outside Snatcher's control.
- Memory-backed storage can involve swap depending on host configuration.
  The supplied container limits disable additional swap allowance where supported.
  Restarted tmpfs storage is ephemeral; deletion is not a secure-erasure guarantee.
- Source platforms receive requests from the server's outgoing IP (or exit node).
- The self-hosted Cobalt container fetches media locally; it is not the meowing.de
  public API. Public DNS at 1.1.1.1 receives DNS queries.
- If Cloudflare or another TLS-terminating proxy is used, that provider handles
  traffic and may retain its own metadata. Local logging rules do not control it.
- Snatcher does not emit access logs. Downloader errors are sanitized and bounded,
  but may contain source identifiers or other non-secret diagnostic details.
  Compose bounds local log size; the sample Caddy access log strips request URIs
  and headers and retains rotated logs for at most 72 hours.

The shared API key is contained in the private Shortcut. Do not publish or forward
it without the operator's permission. Job tokens and signed download links also
grant access: do not share them. Rotating the shared key requires updating everyone's
Shortcut. The operator should notify users of changes to retention or proxy services.
