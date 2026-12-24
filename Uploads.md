# Uploads

Bring your own image, GIF, or MP4 (or M4V — the same container, stored as MP4) into your library so it can be used as a
generation reference or animated into a video — or an MP3 that becomes the
audio reference of a video clip. The same moderation pass as the studio
runs server-side, so a flagged upload throws `NsfwRejectedError`.

Requires the `generate` scope. Uploads open at **Explorer** (403 `UPLOAD_NOT_ALLOWED_FOR_TIER` below). The file size
cap follows the tier: 10 MB Explorer · 25 MB Holder · 50 MB Believer / Supporter · 100 MB Founder (413
`FILE_TOO_LARGE` above it). MP4 / M4V clips open at Holder.

## Node (from a file path)

```ts
const up = await client.uploads.image({ path: './portrait.jpg' });
console.log(up.creationId, up.width, up.height);
```

## From a file your backend received (a Blob / File)

The SDK runs server side: a file a user picks in your web app goes to your backend first, which uploads it.

```ts
const file = form.get('file') as File;   // e.g. a multipart form your backend parsed
const up = await client.uploads.image({ data: file });
```

## From bytes or base64

```ts
await client.uploads.image({ data: myUint8Array, filename: 'ref.png' });
await client.uploads.image({ base64: '...', filename: 'ref.jpg', contentType: 'image/jpeg' });
```

`UploadInput` accepts exactly one source: `path` (Node), `data`
(`Uint8Array | ArrayBuffer | Blob`), or `base64`. `filename` and `contentType`
are optional (inferred when possible; without a filename the file is named after its type, `upload.png`,
`upload.mp3`, …). The server reads the MIME type, never the extension.

Uploads need the `generate` scope. An upload carries the file and waits for the moderation pass, so it gets at least
3 minutes before timing out (a longer client `timeoutMs` wins), and it is never retried by the SDK. Three refusals are
worth a retry later: 429 `UPLOAD_IN_PROGRESS` (too many uploads at once on the account, `max`), 503 `UPLOAD_BUSY`
(the server's upload buffer is full, retry after `retryAfterS`) and 503 `CDN_UNAVAILABLE` (the storage service is
briefly unreachable and nothing was stored, retry after `retryAfterS`).

## File it into a folder

By default an upload lands unfiled at the drive root. `targetFolderId` files
it **directly into a folder** instead — no separate `move` call, and the
duplicate check (below) is scoped to that folder:

```ts
const folder = await client.folders.create({ title: 'Refs' });
const up = await client.uploads.image({ path: './ref.jpg', targetFolderId: folder.folderId });
up.folderId;   // folder.folderId
```

The folder must be one you can write to — your own, or one shared with you
with editor rights (system folders are excluded). Anything else answers 403
`INVALID_FOLDER` and the upload is discarded, not filed at the root.

## Record an edit (lineage)

If the file you're uploading is an edit of a creation you already own — a crop
you made locally, a background you erased — say so, and the platform links the
two:

```ts
await client.uploads.image({ path: './cropped.png', croppedFromCreationId: original.creationId });
await client.uploads.image({ path: './cutout.png', erasedFromCreationId: original.creationId });
```

The two fields are **mutually exclusive** (an upload is one kind of edit), and
both are images-only, on creations you own. The new creation counts as
lineage of the original — it shows up in `creations.list({ usedRef: original })`
— and is filed with the studio's crop / erase edits (crops feed the `crop`
smart collection, erase cut-outs with real transparency feed `alpha`).

## Use it as a reference

```ts
const up = await client.uploads.image({ path: './face.jpg' });
await client.generate.imageWithRefs({
  tool: 'character-ref',
  prompt: 'wearing a wizard hat',
  refCreationIds: [up.creationId],
});
```

An upload that only gives context to a `character-ref` (a place, an outfit, a pose) can be captioned for that:
`sceneDescription: true` makes its generated caption describe the scene, outfit and pose instead of the pictured
subject. Omitted, the caption is the default one.

```ts
const scene = await client.uploads.image({ path: './rooftop.jpg', sceneDescription: true });
```

> Uploaded source files can't be published to the public feed — only your own
> generated creations can.

## Video uploads (MP4 / M4V)

An `.mp4` or `.m4v` clip (the same ISO BMFF container — the platform stores and
serves it as `.mp4`, `outputExtension: '.mp4'`, `mediaKind: 'video'`, `duration`
in seconds) needs an account allowed to upload videos, from Holder (403 `VIDEOS_NOT_ALLOWED`
otherwise). A file the platform cannot read is refused with 400 `INVALID_MEDIA`;
a DRM-protected one — an iTunes / FairPlay purchase, a CENC-encrypted MP4 — with
400 `PROTECTED_MEDIA`. Both are `ValidationError`s: the file is the problem, not
the service, so do not retry them.

```ts
const clip = await client.uploads.image({ path: './clip.m4v' });   // contentType inferred: video/mp4
clip.mediaKind;   // 'video'
```

## An audio reference for a video clip

`uploads.audio()` takes an MP3 — 5 minutes max (400 `AUDIO_TOO_LONG`), from
Explorer, like video (403 `AUDIO_NOT_ALLOWED` below) — and returns an audio creation
(`mediaKind: 'audio'`, `duration` in seconds, no pixels so the file name and
length label it). Pass its id to `generate.video` as `audioCreationId`:
`audioUse: 'music'` lays it under the clip as soundtrack / sound design,
`'voice'` makes it the voice sample the speaking character follows. The audio
counts as one more reference for the price.

```ts
const track = await client.uploads.audio({ path: './theme.mp3' });       // Node
const track2 = await client.uploads.audio({ data: mp3Blob, filename: 'theme.mp3' }); // a Blob / bytes
const clip = await client.generate.video({
  inputCreationId: frame.creationId,
  prompt: 'the band walks on stage as the intro swells',
  audioCreationId: track.creationId,
  audioUse: 'music',
  duration: 5,
});
```

## Duplicate detection

The server de-duplicates uploads **per folder by content hash**: sending the
exact same pixels into the same folder returns `409 DUPLICATE_IN_FOLDER`
(a `ValidationError`). Re-uploading the same file into a *different* folder is
fine, as is uploading different bytes. With `targetFolderId`, the check runs
against that folder.

`checkDuplicate` asks the question **before** you pay for the transfer — an
md5 of the file bytes instead of the file itself:

```ts
import { createHash } from 'node:crypto';
import { readFile } from 'node:fs/promises';

const bytes = await readFile('./ref.jpg');
const md5 = createHash('md5').update(bytes).digest('hex');

const probe = await client.uploads.checkDuplicate(md5, folder.folderId);
// { duplicate: true, existingCreationId: '…', folderId: '…' } — or duplicate: false
if (!probe.duplicate) {
  await client.uploads.image({ data: bytes, filename: 'ref.jpg', targetFolderId: folder.folderId });
}
```

Omit `folderId` to check against the drive root. The probe only needs the
`read` scope, and it is **advisory**: the upload itself still re-checks, so a
concurrent upload can race your `false` — treat it as a hint that saves the
round-trip, not a lock.
