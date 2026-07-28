# Uploads

Bring your own image, GIF, or MP4 into your library so it can be used as a
generation reference or animated into a video. The same moderation pass as the
studio runs server-side, so a flagged upload throws `NsfwRejectedError`.

Requires the `generate` scope.

## Node (from a file path)

```ts
const up = await client.uploads.image({ path: './portrait.jpg' });
console.log(up.creationId, up.width, up.height);
```

## Browser (from a Blob / File)

```ts
const file = input.files[0];        // <input type="file">
const up = await client.uploads.image({ data: file });
```

## From bytes or base64

```ts
await client.uploads.image({ data: myUint8Array, filename: 'ref.png' });
await client.uploads.image({ base64: '...', filename: 'ref.jpg', contentType: 'image/jpeg' });
```

`UploadInput` accepts exactly one source: `path` (Node), `data`
(`Uint8Array | ArrayBuffer | Blob`), or `base64`. `filename` and `contentType`
are optional (inferred when possible).

## Use it as a reference

```ts
const up = await client.uploads.image({ path: './face.jpg' });
await client.generate.imageWithRefs({
  tool: 'character-ref',
  prompt: 'wearing a wizard hat',
  refCreationIds: [up.creationId],
});
```

> Uploaded source files can't be published to the public feed — only your own
> generated creations can.

## Duplicate detection

The server de-duplicates uploads **per folder by content hash**: sending the
exact same pixels into the same folder returns `409 DUPLICATE_IN_FOLDER`
(a `ValidationError`). Re-uploading the same file into a *different* folder is
fine, as is uploading different bytes.
