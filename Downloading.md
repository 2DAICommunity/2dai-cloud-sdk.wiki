# Downloading

`client.cdn` fetches the actual bytes of a creation — image **or** video —
authenticating with your key, so it works for private creations too (needs the
`read` scope). Every method accepts a CDN id, a `Creation`, a `QueueState`, or a
generation result.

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

## Browser

```ts
const blob = await client.cdn.toBlob(gen);
const url = URL.createObjectURL(blob);

// or straight into an <img>:
img.src = await client.cdn.toDataUrl(gen);
```

## Just the URL

```ts
client.cdn.url(gen); // 'https://dapp.2dai.io:444/cdn/file/<id>'
```

This raw URL loads directly in an `<img>` **only for public creations**. Private
creations require the key, so use `fetch` / `toBlob` / `toDataUrl` for those.

## Image or video?

The same methods work for both — the returned `contentType` (and `ext`) tell
them apart (`image/jpeg` → `jpg`, `video/mp4` → `mp4`, …).

```ts
const vid = await client.generate.video({ prompt: '…', inputCreationId: gen.creationId });
const asset = await client.cdn.fetch(vid);
console.log(asset.contentType); // 'video/mp4'
await client.download(vid, { savePath: './clip' }); // → './clip.mp4'
```
