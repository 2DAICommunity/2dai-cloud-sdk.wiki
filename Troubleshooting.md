# Troubleshooting

## Client-side error codes

These come from the SDK itself (`httpStatus` is `0`), before or instead of a
server response:

| Code | Meaning | Fix |
|---|---|---|
| `MISSING_API_KEY` | `new Client({...})` without an `apiKey` | Pass your `2dai_sk_…` key |
| `NO_FETCH` | No global `fetch` in this runtime | Node 22+, or pass `fetch` in `ClientOptions` |
| `NETWORK_ERROR` | The request never reached the API (DNS, offline, TLS) | Check connectivity / `baseUrl` |
| `TIMEOUT` | One HTTP call exceeded `timeoutMs` (default 60 s) | Raise `timeoutMs`, check network |
| `ABORTED` | Your `AbortSignal` fired mid-request | Expected — you cancelled |
| `CLIENT_TIMEOUT` | `waitFor`/blocking generate hit its wait deadline (also when the status could not be read until then) | Collect `err.queueId` with `queue.waitFor`; raise `timeoutMs` in `SubmitOptions`/`WaitOptions` next time. Never re-submit: the job may still finish server-side |
| `BAD_RESPONSE` | 2xx with a non-JSON body (proxy in the way?) | Check `baseUrl` points at the API, not a web page |
| `NO_CDN_ID` | `cdn.*` couldn't extract a CDN id from the argument | Pass a `Creation`/result object or the id string |
| `NO_CREATION_ID` | A `creations.*` op couldn't resolve a creation id | Same idea |
| `NO_INPUT` | `uploads.image` / `uploads.audio` got none of `path`, `data`, `base64` | Pass exactly one source |
| `INVALID_TRANSFORM` | A CDN transform (`width`, `height`, `maxSide`) is not a finite number above 0 | Pass a positive number, or leave it out |
| `RANDOM_NOT_SUPPORTED` | `random` passed to `creations.list` | Call `creations.random()` instead (the server answers the same code, 400, for random on the trash or with `mediaKind: 'audio'`) |
| `UNSUPPORTED` | Node-only option used outside Node (`path`, `savePath`) | Use `data`/`base64` and `cdn.fetch`/`toBlob`/`toDataUrl` |
| `HTTP_<status>` | Server error without a machine code | Inspect `err.httpStatus` / `err.details` |

Server-side codes (`INSUFFICIENT_CREDIT`, `KEY_SPEND_LIMIT_REACHED`,
`MISSING_SCOPE`, `NSFW_REJECTED`, …) are covered in [Errors](Errors).

## Server side, not the browser

- Direct browser calls work only from 2DAI's own origins; in your own web app, call the SDK from your backend (or
  a same-origin proxy that forwards Authorization). Never ship the key to the browser.
- `uploads.image({ path })` and `download(..., { savePath })` are **Node-only**
  (they throw `UNSUPPORTED` elsewhere); use `{ data }` / `{ base64 }` and
  `cdn.fetch()` / `cdn.toBlob()` / `cdn.toDataUrl()` instead.
- `cdn.url()` loads in an `<img>` only for **public** creations — private ones
  need the key, so your backend fetches them (`cdn.fetch` / `toDataUrl`) and serves the bytes.

## Retries, rate limits & pagination

- Reads (every **GET**, and the Studio quote) auto-retry on `429` / `5xx` / network errors up to `maxRetries`
  (default 2) with exponential backoff, honouring a server `Retry-After` header.
  **Writes never auto-retry** — generation submits above all (they may charge); the server
  de-duplicates YOUR immediate retry of an identical call by itself (~5 s
  window). Pass a hex `clientToken` (`[0-9a-f]{1,64}`) to set the window.
- A wait (`generate.*` with `wait: true`, `queue.waitFor`, `studio.runs.waitFor`) reads again after a failed status
  read until its own deadline (SDK ≥ 3.7.0), so a 429 or an API restart while a job renders is not an error.
- A `RateLimitError` that survives the retries means sustained pressure —
  space out your calls. An empty 429 (`HTTP_429`) is the IP throttle: it lasts a fixed time (from 15 minutes).
- A download that still answers 503 after the retries (the file store is busy, or a watermark could not be applied
  this time) is transient: wait a little and fetch again (see [Downloading](Downloading#busy-answers-and-retries)).
- `creations.list` returns at most **100 rows** per call (`limit` clamped to
  1..100, default 20). Page with the cursor:

```ts
let before: string | undefined;
do {
  const page = await client.creations.list({ limit: 100, beforeDate: before });
  handle(page.creations);
  before = page.nextBeforeDate;
} while (before);
```

## The generation seems stuck

`generate.*` waits up to `timeoutMs` (default 5 min, 20 min for a video job since 3.2.0). Heavy qualities can be
slow at peak times, and when all render capacity is busy a job waits in the
queue (`pending`) until capacity frees up — it ends `expired` and is refunded if
none does before its queue deadline. If your wait times out, the job usually
still completes — the `TimeoutError` carries its `queueId`:

```ts
const state = await client.queue.get(err.queueId);   // 'processing' | 'completed' | …
```

## `generate.similar` rejects my creation

Two kinds of rows can't be re-derived, by design: **raw uploads** (nothing was
generated, there are no parameters to replay) and **wallpaper-resize** outputs
(their pricing dimension isn't stored on the creation). Both come back as a
400 `ValidationError` with `REGEN_UNSUPPORTED_TOOL`. `REGEN_MISSING_SOURCE` /
`REGEN_MISSING_PROMPT` mean the stored row lost what its tool needs — usually
because a reference was permanently deleted. Re-submit through the normal
`generate.*` method instead.

## An old `queueId` 404s

It shouldn't: settled queue rows are archived (never deleted) once they age
past your newest ~200, and `queue.get` reads the archive transparently. A
`NotFoundError` on a stored id means the id is wrong or belongs to another
account — not that it expired.
