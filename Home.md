Snatcher is a lightweight, self-hosted Go API around Cobalt for Apple Shortcuts.
It turns a shared URL into an ordered list of downloadable media items.
Start with [[Deployment]], then use [[API]] to connect your Shortcut.

- [[Deployment]] — Docker setup, networking, and updates.
- [[Configuration]] — Required settings, defaults, and optional overrides.
- [[API]] — Download options, responses, and Shortcut integration.
- [[Development]] — Local builds and publishing images to GHCR.

Snatcher requires a working Cobalt instance. It resolves media URLs; it does not
store, stream, or transcode the files itself.

[Source code](https://github.com/mhmdxsadk/snatcher)
