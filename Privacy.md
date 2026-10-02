# Privacy

Snatcher downloads the links you submit on the operator's server and temporarily
stores the resulting media. Access requires an API key.

- The operator and anyone administering the host can access downloaded files.
- Files and job records normally expire 15 minutes after completion, failure, or
  cancellation; the operator can change JOB_TTL. Cleanup runs every minute.
- An optional delete request removes completed files early. Copies saved on your
  device are outside Snatcher's control.
- Memory-backed storage can involve swap depending on host configuration.
  The supplied container limits disable additional swap allowance where supported.
  Restarted tmpfs storage is ephemeral; deletion is not a secure-erasure guarantee.
- Source platforms receive requests from the server's outgoing IP (or exit node).
- If configured, the Cobalt fallback receives media requests. Its operator and
  the configured DNS resolver may observe request metadata.
- If Cloudflare or another TLS-terminating proxy is used, that provider handles
  traffic and may retain its own metadata. Local logging rules do not control it.
- Snatcher does not emit access logs. Downloader errors are sanitized and bounded,
  but may contain source identifiers or other non-secret diagnostic details.
  Compose bounds local log size; the sample Caddy access log strips request URIs
  and headers and retains rotated logs for at most 72 hours.

Treat API keys, job tokens, and signed download links as credentials. Clients
storing an API key must update it when the key is rotated. Retention, DNS, and
proxy behavior depend on the deployment's configuration.
