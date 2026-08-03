# REST API

Everything the SDK does is plain HTTP — use it from Python, Go, Rust, curl or
anything that speaks JSON. This page is the raw contract; if you're on
JavaScript or TypeScript, the [SDK](Getting-Started) wraps all of it (polling,
retries, typed errors) and you can skip this.

- **Base URL** — `https://dapp.2dai.io:444/v1`
- **Auth** — `Authorization: Bearer 2dai_sk_<keyId>_<secret>` on every request.
  Header only; there is no query-param or cookie fallback.
- **Content type** — `application/json` except `POST /v1/uploads`
  (`multipart/form-data`).
- **User-Agent** — optional, but it decides how your creations are *labelled*.
  See below.

Get a key in the dashboard: **Integrations → API keys**. See
[Keys & Scopes](Keys-and-Scopes) for the scope matrix and spend caps.

---

## User-Agent and the `source` label

Every creation carries a `source`, and the dashboard uses it to file your work:
Cloud Drive → Activities has an **SDK** collection and an **MCP** collection, and
the lightbox shows a matching origin pill. The server derives `source` from your
`User-Agent`.

| You send | `source` | Where it lands |
|---|---|---|
| `2dai-cloud-sdk/2.1.0` | `sdk` | SDK collection |
| `2dai-cloud-sdk/2.1.0 2dai-mcp-server/1.0.0` | `mcp` | MCP collection |
| anything else, or nothing | `api` | neither — plain API history |

```bash
curl -X POST https://dapp.2dai.io:444/v1/generate/image \
  -H "Authorization: Bearer $TWODAI_API_KEY" \
  -H "User-Agent: 2dai-cloud-sdk/2.1.0" \
  -H "Content-Type: application/json" \
  -d '{"prompt":"a lighthouse at dusk"}'
```

**Omitting it is fine** — nothing is gated on the header. The request succeeds,
the generation runs, you are charged the same. You simply land as `api` instead
of `sdk`, which is the honest label for a raw REST caller anyway. Send the SDK
token only if you genuinely want your traffic grouped with the SDK's.

The token must be a **whole `name/version` word with a full `x.y.z` version**.
These do NOT match, and fall back to `api`:

```
2dai-cloud-sdk            ← no version
2dai-cloud-sdk/2.0        ← not x.y.z
2dai-cloud-sdk-fork/2.0.2 ← different name
my-app (uses 2dai-cloud-sdk)
```

Matching used to be a loose substring search, which mislabelled anything merely
*mentioning* the name; it is strict as of the 2026-07-29 API build. This is
attribution, never authorisation — no scope, quota or price depends on it, and
forging a token only mislabels your own work in your own drive.

---

## The one thing to understand: generation is asynchronous

A generate call **does not return an image**. It returns a `queueId`; you then
poll `GET /v1/queue/:queueId` until `status` is `completed`, at which point the
row carries `creationId`, `outputCdnId` and `downloadUrl`.

```bash
# 1 · submit
curl -X POST https://dapp.2dai.io:444/v1/generate/image \
  -H "Authorization: Bearer $TWODAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt":"a lighthouse at dusk","width":1456,"height":816}'
# → {"queueId":"a1b2…","status":"pending","costUsd":0.07}

# 2 · poll until completed
curl "https://dapp.2dai.io:444/v1/queue/a1b2…" \
  -H "Authorization: Bearer $TWODAI_API_KEY"
# → {"queueId":"a1b2…","status":"completed","creationId":"…","downloadUrl":"/cdn/file/…"}

# 3 · fetch the bytes (same bearer)
curl -L "https://dapp.2dai.io:444/cdn/file/<outputCdnId>" \
  -H "Authorization: Bearer $TWODAI_API_KEY" -o out.jpg
```

Poll every 2 s or so. Terminal statuses: `completed`, `failed`, `cancelled`,
`timeout`, `expired`, `dismissed`. Non-terminal: `pendingCharge`, `pending`,
`processing`.

---

## Errors

Every error is JSON with an `error` code, sometimes plus context fields:

```json
{ "error": "KEY_SPEND_LIMIT_REACHED", "costUsd": 0.07, "spentUsd": 5, "spendLimitUsd": 5 }
```

Three can come back from **any** endpoint:

| HTTP | Code | Meaning |
|---|---|---|
| 401 | `INVALID_API_KEY` | Bad, malformed or revoked key |
| 401 | `ACCOUNT_UNAVAILABLE` | Account can't use the app (banned, terms pending…) |
| 403 | `MISSING_SCOPE` | Key lacks the scope; body carries `requiredScope` + `scopes` |

Per-endpoint codes are listed below. [Error Handling](Errors) maps them to the
SDK's typed classes.

> JSON responses omit keys whose value is undefined — treat every optional field
> as "may be absent" rather than "may be null".

---

## Account

### `GET /v1/me` — scope `read`

No parameters.

```json
{
  "userId": "0029e8ae…",
  "username": "2DAI",
  "creditUsd": 99855.65,
  "tier": "tier5",
  "key": { "keyId": "5zmvg7rj", "label": "E2E Tests",
           "scopes": ["read","generate","manage","publish"],
           "spendLimitUsd": null, "spentUsd": 1.36 }
}
```

`spendLimitUsd: null` means uncapped. Your account credit is always the real
limit.

---

## Generation

All three submit endpoints return the same shape:

```json
{ "queueId": "…", "status": "pending", "costUsd": 0.07 }
```

`costUsd` is present only when the call was charged.

### `POST /v1/generate/image` — scope `generate`

| Field | Req | Type | Default | Notes |
|---|---|---|---|---|
| `prompt` | ✅ | string | — | non-empty, ≤ 2000 chars |
| `style` | | string | `auto` | `auto` lets the server pick; `raw` disables styling |
| `quality` | | string | `auto` | `fast`, `normal`, `high`, `max`, `ultra`, `ultimate` (top two are tier-gated) — `auto` draws from the qualities your tier allows |
| `width` / `height` | | number | 1024 | clamped 1–8192 |
| `negativePrompt` | | string | — | ≤ 2000 chars |
| `enhanced` | | boolean | `false` | rewrite the prompt with TIXI (the 2DAI prompt agent) before generating; ~2 s, no extra credit. Your text stays in `prompt`, the rewrite lands in `finalPrompt` |
| `allowNSFW` | | boolean | `false` | requires the tier that permits it |
| `refCreationIds` | | string[] | — | up to 3 |
| `clientToken` | | string | derived | idempotency; `[0-9a-f]{1,64}` |

### `POST /v1/generate/image-with-refs` — scope `generate`

| Field | Req | Type | Notes |
|---|---|---|---|
| `tool` | ✅ | enum | `face-ref` \| `character-ref` \| `style-transfer` |
| `refCreationIds` | ✅ | string[] | ≥ 1; up to 6 for the ref tools, 3 for style transfer |
| `prompt` | ✅ | string | required in practice for all three tools |
| `quality`, `width`, `height`, `allowNSFW`, `clientToken` | | | as above |
| `extractionDirective` | | enum | style-transfer only: `style` (default) \| `composition` \| `styleAndComposition` |

> There is no `enhanced` field here: **face-ref and character-ref always run TIXI**
> server-side (their directives are built around it), so expect the same ~2 s of
> prompt-rewriting latency whether you ask for it or not. Style-transfer runs a
> two-step TIXI pass of its own.

Endpoint-specific errors: `400 INVALID_TOOL`, `400 REFS_REQUIRED`,
`403 TOOL_NOT_ALLOWED_FOR_TIER`, `400 INVALID_EXTRACTION_DIRECTIVE`.

### `POST /v1/generate/video` — scope `generate`

| Field | Req | Type | Default | Notes |
|---|---|---|---|---|
| `inputCreationId` | ✅ | string | — | the still to animate |
| `prompt` | | string | auto | empty falls back to a motion default |
| _(no `enhanced`)_ | | — | — | video prompts are never TIXI-rewritten on this surface |
| `style` | | string | `auto` | motion styles |
| `quality` | | string | `auto` | `ultra` / `ultimate` are tier-gated |
| `duration` | | number | `6.5` | one of `5`, `6.5`, `7.5` — `7.5` needs Supporter+ |
| `frameInterpolation` | | boolean | `false` | |
| `allowNSFW`, `clientToken` | | | as above |

Endpoint-specific errors: `400 INPUT_CREATION_REQUIRED`,
`400 INVALID_INPUT_CREATION_ID`, `400 INVALID_DURATION`, `403 INSUFFICIENT_TIER`.

### `POST /v1/generate/similar` — scope `generate`

Body: `{ "creationId": "…" }`. The server re-derives the original tool's
submit from the stored row (prompt, style, quality, dimensions, references)
and queues it like any other generation — same ticket response, same pricing,
same gates, and the per-key spend cap applies. The new creation records its
parent in `retriedFromCreationId`.

Endpoint-specific errors: `400 MISSING_CREATION_ID`,
`404 CREATION_NOT_FOUND` (unknown, not yours, or deleted),
`400 CREATION_UNAVAILABLE` (in trash),
`400 REGEN_UNSUPPORTED_TOOL` (raw upload or wallpaper-resize row),
`400 REGEN_MISSING_SOURCE` / `400 REGEN_MISSING_PROMPT` (the stored row lacks
what the tool needs).

### Errors shared by all submits

| HTTP | Code | Extra fields |
|---|---|---|
| 400 | `INVALID_PROMPT`, `INVALID_STYLE`, `INVALID_QUALITY` | — |
| 402 | `INSUFFICIENT_CREDIT` | `costUsd`, `creditUsd`, `deficitUsd` |
| 402 | `KEY_SPEND_LIMIT_REACHED` | `costUsd`, `spentUsd`, `spendLimitUsd` |
| 403 | `QUALITY_NOT_ALLOWED_FOR_TIER` | `quality` |
| 403 | `NSFW_REFS_BLOCKED` | `blockedCreationIds` |
| 409 | `QUEUE_LIMIT_REACHED` | `maxPending`, `current` |
| 409 | `IDEMPOTENT_RETRY` | — (your identical retry was de-duplicated) |
| 413 | `STORAGE_QUOTA_EXCEEDED` | `bytesUsed`, `quotaBytes` |
| 503 | `PRICING_UNAVAILABLE` | — |

Both credit errors fire **before** any charge.

### `GET /v1/queue/:queueId` — scope `read`

```json
{
  "queueId": "…", "status": "completed", "costUsd": 0.07,
  "creationId": "…", "outputCdnId": "…", "downloadUrl": "/cdn/file/…",
  "createdAt": "…", "completedAt": "…"
}
```

`error` carries the failure reason on failed rows. `404 QUEUE_ITEM_NOT_FOUND`
if the id is unknown **or** belongs to someone else.

Settled rows past your newest ~200 are eventually moved to an archive
(never deleted); this endpoint reads the archive transparently, so a stored
`queueId` keeps resolving with its terminal status and `creationId`.

---

## Creations

### `GET /v1/creations` — scope `read`

Query: `limit` (default 20, max 100) · `beforeDate` (cursor) ·
`folderId` (`__root__` = ungrouped) · `trashed` (`1`/`true`/`yes`) ·
`usedRef` (a creation id — only creations BUILT FROM it: any reference slot
or lineage parent counts, clone families expanded; `400 INVALID_USED_REF` on
a malformed id).

```json
{
  "creations": [{
    "creationId": "…", "prompt": "…", "toolKind": "image-gen",
    "style": "…", "quality": "high", "aiModel": "gen7.1",
    "outputCdnId": "…", "downloadUrl": "/cdn/file/…",
    "width": 2048, "height": 2048,
    "isUploaded": false, "source": "sdk", "creationDate": "…"
  }],
  "nextBeforeDate": "…"
}
```

`nextBeforeDate` is present only when a further page may exist — feed it back as
`beforeDate` to paginate. `source` is `web` (studio), `sdk`, `mcp` or `api`.

### `GET /v1/creations/:id` — scope `read`

Returns `{ "creation": { … } }` — the full owner view: prompts, dimensions,
references, NSFW rating, lineage, folder, timestamps, plus `downloadUrl`.
Note the key is `creation.id` here, not `creationId`.
`404 CREATION_NOT_FOUND` when unknown, not yours, or deleted.

### Organising — scope `manage`

| Endpoint | Body | Returns |
|---|---|---|
| `POST /v1/creations/:id/move` | `{ folderId }` — `null`/`__root__` detaches | `{ creationId, folderId }` |
| `POST /v1/creations/:id/trash` | — | `{ creationId, trashed: true }` |
| `POST /v1/creations/:id/restore` | — | `{ creationId, trashed: false }` |
| `DELETE /v1/creations/:id` | — | `{ creationId, deleted: true }` |
| `POST /v1/creations/:id/clone` | — | `{ creation }` (full owner view of the copy) |

Permanent delete requires the creation to be **in trash first**, else
`409 NOT_IN_TRASH`. Other codes: `404 CREATION_NOT_FOUND`, `403 NOT_AUTHORIZED`,
`410 ALREADY_DELETED`, `403 INVALID_FOLDER`.

Clone makes a byte-identical duplicate (images only) with its own CDN file,
inheriting the original's description/tags/moderation verdict; no credit
cost, but the upload tier + storage-quota gates apply. Clone-specific codes:
`403 CLONE_FORBIDDEN`, `400 CLONE_UNSUPPORTED_MEDIA` (video/gif),
`409 CREATION_HAS_NO_MEDIA`, `403 UPLOAD_NOT_ALLOWED_FOR_TIER`,
`413 STORAGE_QUOTA_EXCEEDED`.

### Publishing — scope `publish`

| Endpoint | Returns |
|---|---|
| `POST /v1/creations/:id/publish` | `{ creationId, isPublicShared: true }` |
| `POST /v1/creations/:id/unpublish` | `{ creationId, isPublicShared: false }` |

`409 CREATION_IN_TRASH` — restore it first.
`409 UPLOADED_NOT_PUBLISHABLE` — uploaded source files can't be published, only
your own generations.

---

## Uploads

### `POST /v1/uploads` — scope `generate`

`multipart/form-data` with a single file field named **`file`**. Optional text
fields: `targetFolderId`, `croppedFromCreationId`, `erasedFromCreationId`.

```bash
curl -X POST https://dapp.2dai.io:444/v1/uploads \
  -H "Authorization: Bearer $TWODAI_API_KEY" \
  -F "file=@./ref.jpg"
```

Accepted types: JPEG, PNG, WebP, GIF, MP4 (video uploads are tier-gated).
Per-account size cap applies (10 MB on the base tier).

Returns the created creation object directly (not wrapped).

Notable errors: `400 NO_FILE`, `400 INVALID_MIME`, `403 UPLOAD_NOT_ALLOWED_FOR_TIER`,
`403 VIDEOS_NOT_ALLOWED`, `403 NSFW_REJECTED`, `413 FILE_TOO_LARGE`,
`413 STORAGE_QUOTA_EXCEEDED`, `409 DUPLICATE_IN_FOLDER` (identical bytes already
in that folder), `429 UPLOAD_IN_PROGRESS`.

---

## Folders

| Endpoint | Scope | Body / query | Returns |
|---|---|---|---|
| `GET /v1/folders` | `read` | `limit` (default 20, max 100) · `beforeDate` (cursor) · `sort` | `{ folders: [...], nextBeforeDate }` |
| `POST /v1/folders` | `manage` | `{ title, description? }` — title ≤ 40, description ≤ 500 | `{ folder }` |
| `PATCH /v1/folders/:id` | `manage` | `{ title?, description? }` — at least one | `{ folder }` |
| `DELETE /v1/folders/:id` | `manage` | `?trashContents=1` also trashes the contents | `{ folderId, deleted: true }` |

Folder shape:

```json
{ "folderId": "…", "title": "…", "description": "…", "icon": "…",
  "kind": "private", "isPublicShared": false, "isShared": false,
  "posterCreationId": "…", "createdAt": "…", "updatedAt": "…" }
```

The list is newest-first by `createdAt` by default, and `nextBeforeDate` is
present only when a further page may exist — feed it back as `beforeDate`, same
as `GET /v1/creations`.

`sort` accepts the same vocabulary as the dashboard: `index`, `date-desc`,
`date-asc`, `name-asc`, `name-desc`, `update-desc`. Note the interaction with the
cursor: `beforeDate` filters on the creation date, so it can only page a
date-descending sequence without skipping or repeating rows. Ask for
`name-asc` (or any non-date order) and you get your ordering, but
**`nextBeforeDate` is omitted** — raise `limit` instead, which at 100 covers any
realistic number of collections. The alternative, accepting `sort` and handing
back a cursor that silently corrupts the sequence, would be the worse contract.

Errors: `400 INVALID_TITLE` (with `maxLength`), `400 NO_UPDATES`,
`400 FIXED_KIND_PROTECTED` (system folders can't be renamed or deleted),
`404 NOT_FOUND`, `403 NOT_AUTHORIZED`.

---

## Downloading

### `GET /cdn/file/:cdnId` — scope `read`

Send the same bearer; the response is the raw bytes (not JSON), with
`content-type`, `content-length` and `etag` passed through.

```bash
curl -L "https://dapp.2dai.io:444/cdn/file/<outputCdnId>" \
  -H "Authorization: Bearer $TWODAI_API_KEY" -o out.jpg
```

You can append an extension (`/cdn/file/<id>.jpg`) and pass CDN transform
params: `?s=<px>` scales the longest edge keeping the aspect ratio (what you
want for previews), `?w=<px>` / `?h=<px>` target one axis and may crop. `?s`
takes precedence over `?w` / `?h` when both are sent.

```bash
curl -L "https://dapp.2dai.io:444/cdn/file/<id>?s=512" \
  -H "Authorization: Bearer $TWODAI_API_KEY" -o preview.jpg
```

Publicly-shared creations serve without auth; everything else requires the key
that owns them. `404` for unknown ids, `403` when the key may not see that file.

---

## Limits worth knowing

- **Pending generations** are capped per tier (4 on the base tier) —
  `409 QUEUE_LIMIT_REACHED` when you exceed it. Poll and retry.
- **Pagination** — `limit` maxes out at 100.
- **JSON bodies** are capped at 5 MB; prompts at 2000 characters.
- **Idempotency** — submits carry a `clientToken`. Re-sending an identical call
  within a few seconds returns `409 IDEMPOTENT_RETRY` instead of charging twice.
  Pass your own token to control the window.
- **Rate/abuse** — repeated auth failures and 404s count against your IP; a
  blocked IP gets `429` with an empty body on every route.
