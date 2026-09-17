`GET /health` (also `HEAD`) checks that Snatcher is running. It does not contact
Cobalt and does not require authentication.

## Download

`POST /download` requires `Content-Type: application/json` and your `X-API-Key`
header. Send a JSON object with these fields:

| Field | Accepted values | Default |
| --- | --- | --- |
| `url` | An HTTP(S) media URL without credentials | Required |
| `quality` | `720`, `1080`, `1440`, `2160`, `max` | `1080` |
| `mode` | `auto` (normal), `audio` (audio only), `mute` (video without audio) | `auto` |
| `audioFormat` | `mp3`, `best` | `mp3` |

All request field values are strings, including `quality`. For example:

```sh
curl --fail-with-body 'http://YOUR_SNATCHER_HOST:8080/download' \
  -H 'Content-Type: application/json' \
  -H 'X-API-Key: YOUR_API_KEY' \
  --data '{"url":"https://www.instagram.com/reel/POST_ID/"}'
```

Replace the host, key, and media URL with your own values. Use your public HTTPS
endpoint instead when accessing Snatcher through a reverse proxy.

Quick Snatch only needs `url` in its JSON body; it still needs the API-key header.
Requests are limited to 16 KiB; unknown fields
and invalid options are rejected. These options request Cobalt's available
formats; they do not guarantee a particular source quality.

## Response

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

## Shortcut flow

1. Receive the shared media URL.
2. Use **Get Contents of URL** to POST to your Snatcher `/download` endpoint.
   In the JSON body, add a text field named `url` and set it to the shared URL
   variable. Include the headers above.
3. Check `status`. If it is `error`, display `error.message` and stop.
4. Repeat over `items`, download each `url`, and save compatible images/videos
   to Photos. Save audio and unsupported formats to Files.

For galleries, normal mode returns the visual items without separate background
audio. Audio mode requests the gallery audio and returns `audio_unavailable`
if none is available. File-type hints do not guarantee Photos compatibility.
