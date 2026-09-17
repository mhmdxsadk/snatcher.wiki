`GET /health` (also `HEAD`) checks that Snatcher is running. It does not contact
Cobalt and does not require authentication.

`POST /download` requires `Content-Type: application/json` and your `X-API-Key`
header. Send a JSON object with these fields:

| Field | Accepted values | Default |
| --- | --- | --- |
| `url` | An HTTP(S) media URL without credentials | Required |
| `quality` | `720`, `1080`, `1440`, `2160`, `max` | `1080` |
| `mode` | `auto`, `audio`, `mute` | `auto` |
| `audioFormat` | `mp3`, `best` | `mp3` |

Quick Snatch only needs `url`. Requests are limited to 16 KiB; unknown fields
and invalid options are rejected. These options request Cobalt's available
formats; they do not guarantee a particular source quality.

Successful responses have the same shape for single files and galleries:

```json
{"status":"success","items":[{"url":"https://media.example/clip.mp4","filename":"clip.mp4","type":"video"}]}
```

Download each item's `url` promptly, then save it to Photos or Files. Gallery
order is preserved. `filename` is optional, and `type` is a hint inferred from
Cobalt's metadata: `photo`, `video`, `gif`, `audio`, or `unknown`. Snatcher resolves
URLs; it does not download or transcode media. Media needing local processing
returns `processing_required`.

Errors use `{"status":"error","error":{"code":"...","message":"..."}}`.
Authentication failures return HTTP 401; rate and concurrency limits return 429
with `Retry-After`. Display `error.message` in the Shortcut instead of attempting
to download an item from an error response.
