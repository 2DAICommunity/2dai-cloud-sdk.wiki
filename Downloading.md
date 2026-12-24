# Downloading

`client.cdn` fetches the actual bytes of a creation — image **or** video —
authenticating with your key, so it works for private creations too (needs the
`read` scope). Every method accepts a CDN id, a `Creation`, a `QueueState`, or a
generation result.

## Busy answers and retries

A download is a GET, so the SDK retries it by itself on a 429, a 5xx or a network error: up to `maxRetries` more
attempts (default 2, so 3 in all), each waiting the server's `Retry-After`, capped at 15 s, or a short backoff when
there is none. Two 503s are expected and pass with that wait:

| What happened | `Retry-After` | What the SDK throws if it still fails after the retries |
|---|---|---|
| The file store is busy | about 30 s | `ApiError`, `code` `MEMORY_BUSY` (SDK ≥ 3.1.0) |
| A watermark could not be applied this time (a watermarked download, such as `watermark: true`, image or video) | 10 s | `ApiError`, `httpStatus` 503, `code` `WATERMARK_BUSY` (SDK ≥ 3.8.3; older versions put the server's sentence in `code`: « Video watermark failed, retry shortly » or « Image watermark failed, retry shortly »), `details.details.retryAfterS` 10 |

The unwatermarked file is never sent in place of a watermarked one. After a 503 that survived the retries, wait a
little and fetch again; the creation itself is fine and nothing was charged.

```ts
import { ApiError } from '2dai-cloud-sdk';

try {
  await client.cdn.download(gen, { watermark: true, savePath: './share' });
} catch (err) {
  if (err instanceof ApiError && (err.code === 'WATERMARK_BUSY' || err.code === 'MEMORY_BUSY')) {
    // the SDK already waited and retried: try again a little later
  } else throw err;
}
```

## Save to disk (Node)

```ts
const path = await client.cdn.download(gen, { savePath: './out' });
// → './out.jpg'  (extension inferred from the content type)

// shortcut on the client:
await client.download(gen, { savePath: './out' });
```

## Get the bytes

```ts
const asset = await client.cdn.fetch(gen);
// { bytes: Uint8Array, contentType: 'image/jpeg', ext: 'jpg' }
```

## A Blob or a data URL (your backend)

The SDK runs server side. To show a private creation in your web app, your backend fetches it and serves the bytes
(or a data URL) to its page:

```ts
const blob = await client.cdn.toBlob(gen);         // a Blob
const dataUrl = await client.cdn.toDataUrl(gen);   // 'data:image/jpeg;base64,…', ready for an <img src>
```

## Previews and thumbnails

Pass a transform and the CDN resizes the asset **before** it sends the bytes —
nothing is decoded or re-encoded on your side, so a grid of previews costs a
fraction of a grid of full assets. On a 2496×1664 generation measured against
production: 1164 kB untouched, 132 kB at `maxSide: 512`, 47 kB at `maxSide: 256`.

```ts
// A preview: `maxSide` scales the longest edge and keeps the aspect ratio,
// so it works for portrait and landscape without knowing which you got.
const preview = await client.cdn.fetch(gen, { maxSide: 512 });

// Transforms compose with savePath — a thumbnail written straight to disk.
await client.cdn.download(gen, { maxSide: 256, savePath: './thumb' });

// And with abort: the signal now travels in the same options object.
const ctrl = new AbortController();
const blob = await client.cdn.toBlob(gen, { maxSide: 512, signal: ctrl.signal });
```

`maxSide` (`?s`) is the one you want for previews, thumbnails and contact sheets.
`width` (`?w`) and `height` (`?h`) target those axes specifically, which means the
result can be cropped to fit — reach for them only when a layout needs an exact
dimension. Sending `maxSide` alongside either is pointless — the CDN gives `?s`
precedence over `?w` / `?h`.

Values must be finite and greater than zero, or the call throws
`ApiError('INVALID_TRANSFORM')` before any request leaves the process — a `NaN`
slipping in from a parsed query string fails at your call site instead of coming
back as a CDN error. Fractions are rounded to whole pixels.

`fetch`, `toBlob` and `toDataUrl` still take a bare `AbortSignal` as their second
argument, so code written before transforms existed keeps working unchanged:

```ts
const asset = await client.cdn.fetch(gen, ctrl.signal); // still valid
```

## Watermark

`watermark: true` (`?watermark=1`) overlays the 2DAI watermark on the returned bytes, bottom right: on an image,
or on every frame of a video. It composes with the resize options and with `savePath`; an audio file is served as
is. When the watermark cannot be applied right now the answer is a 503 the SDK retries (see
[Busy answers and retries](#busy-answers-and-retries)).

```ts
const marked = await client.cdn.fetch(gen, { watermark: true, maxSide: 1024 });
await client.cdn.download(gen, { watermark: true, savePath: './share' });
client.cdn.url(gen, { watermark: true });   // '…/cdn/file/<id>?watermark=1'
```

## Just the URL

```ts
client.cdn.url(gen);                   // 'https://api.2dai.io/cdn/file/<id>'
client.cdn.url(gen, { maxSide: 512 }); // '…/cdn/file/<id>?s=512'
```

The URL is built on `baseUrl` (default `https://api.2dai.io`). The `downloadUrl` of the SDK's objects is already
absolute, on the same origin. Over raw REST it is relative and lives outside `/v1`: GET `https://api.2dai.io` +
`downloadUrl`, not `https://api.2dai.io/v1` + `downloadUrl`.

This raw URL loads directly in an `<img>` **only for public creations**. Private
creations require the key, so use `fetch` / `toBlob` / `toDataUrl` for those —
they accept the same transform.

## Image or video?

The same methods work for both — the returned `contentType` (and `ext`) tell
them apart (`image/jpeg` → `jpg`, `video/mp4` → `mp4`, …).

```ts
const vid = await client.generate.video({ prompt: '…', inputCreationId: gen.creationId });
const asset = await client.cdn.fetch(vid);
console.log(asset.contentType); // 'video/mp4'
await client.download(vid, { savePath: './clip' }); // → './clip.mp4'
```
