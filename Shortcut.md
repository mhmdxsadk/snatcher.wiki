# Apple Shortcut

Use your Snatcher HTTPS origin and API key in the actions below. Keep the key in
the Shortcut shared with your trusted group; remove it before publishing or
sharing an exported Shortcut outside that group.

## Input and submission

1. Receive URLs from the Share Sheet. For no input, choose Ask For a URL.
2. Store the input as mediaURL. If multiple URLs are supplied, select one or run
   this entire flow separately for each URL.
3. Get Contents of URL: https://YOUR_HOST/v2/snatch, method POST.
   Set X-API-Key to your key and the request body to JSON with url = mediaURL.
4. Store the result as response. If status is error, get error then message,
   show an alert, and Stop This Shortcut.
5. Get token from response and store it as jobToken. Keep it separate from response
   so each polling result cannot overwrite it.
6. Get id from response and create jobURL = https://YOUR_HOST/v2/jobs/[id].
   The submission Location header also provides this path, relative to your origin.

## Poll and save

Repeat 240 times:

1. Wait five seconds.
2. Get Contents of jobURL with method GET, the same X-API-Key header, and X-Job-Token = jobToken.
3. Store this new response and read its status.
4. If completed: get items, then Repeat with Each item:
   - Get url from Repeat Item (already an absolute signed URL).
   - Get Contents of that URL with GET; no API key is needed.
   - Save video/photo results to Photos. For audio, use Save File instead.
   After the inner repeat, optionally DELETE jobURL using both headers to remove
   the saved files early. Then show a success notification and Stop This Shortcut.
5. If failed: read error directly as text, show it, and stop.
6. If error: read error.message, show it, and stop.
7. If cancelled: show a cancellation alert and stop.
8. Otherwise queued/running should continue polling.

After the outer repeat ends, show a timeout alert. This is a client waiting limit,
not a server cancellation: jobs can spend time queued before their 15-minute
execution deadline starts. POST to jobURL/cancel with X-API-Key and X-Job-Token if you want to
cancel the outstanding job.

The 240 waits total 20 minutes plus request time; iOS may interrupt a long-running
Shortcut sooner. Keep the Shortcut active while processing. Where your HTTP
client exposes Retry-After on 429/503, honor it before retrying rather than
repeatedly submitting new jobs.

## Existing Shortcuts

Replace /v1 with /v2 in the submit and poll URLs, and any cancellation action.
Existing /v2 Shortcuts must now save token from submission and include X-Job-Token
in every poll/cancel/delete request. Keep the completion, error, and cancellation branches separate. A failed job's
error is a string; an API error's error is an object containing message.

Place Stop This Shortcut after successful saving inside the completed branch,
so the outer polling loop cannot download the same items repeatedly. Place the
timeout alert outside the outer repeat.
