# API Reference

## `new Client(options)`

```ts
interface ClientOptions {
  apiKey: string;               // required — '2dai_sk_…'
  baseUrl?: string;             // default 'https://api.2dai.io' (the old 'https://dapp.2dai.io:444' keeps working)
  fetch?: typeof fetch;
  timeoutMs?: number;           // default 60000; an upload gets at least 180000
  maxRetries?: number;          // default 2 — retries of a read (every GET, and a Studio quote) on 429 / 5xx /
                                // network errors, honouring Retry-After. A write is never sent twice.
  integration?: 'sdk' | 'mcp' | 'telegram';  // default 'sdk'
  integrationVersion?: string;  // semver, e.g. '1.4.0'
}
```

`integration` is a closed set, not a free-form User-Agent: the server derives
each creation's `source` from the client token, and `source` is what puts a row
in the dashboard's SDK / MCP collections and picks its origin pill. Only the
official 2DAI MCP server sends `'mcp'`, and only the official Telegram bot
`'telegram'` (its video stops at `high`) — your own app, a script or a backend job
leaves this alone and lands as `sdk`. `integrationVersion` rides along for
diagnostics and must look like `1.2.3` (a prerelease or build suffix is fine);
a malformed value is replaced by `0.0.0` rather than omitted — the token has to
match `name/x.y.z` for the server to recognise the integration at all, so an
honest placeholder beats losing the attribution.

- `client.baseUrl: string`
- `client.me(signal?): Promise<Account>`
- `client.download(ref, opts?: DownloadOptions)` — shortcut for `client.cdn.download`

## `client.generate`

```ts
generate.image(params: ImageParams, opts?: SubmitOptions): Promise<GenerationResult>       // { wait:true } default
generate.image(params: ImageParams, opts: { wait:false } & SubmitOptions): Promise<QueueTicket>
generate.imageWithRefs(params: RefParams, opts?): Promise<GenerationResult | QueueTicket>
generate.wallpaper(params: WallpaperParams, opts?): Promise<GenerationResult | QueueTicket>
generate.artisticStyle(params: ArtisticStyleParams, opts?): Promise<GenerationResult | QueueTicket>   // curated artistic style
generate.video(params: VideoParams, opts?): Promise<GenerationResult | QueueTicket>
generate.similar(ref: CreationRef, opts?: SimilarOptions): Promise<GenerationResult | QueueTicket>   // re-run a stored creation; a clip steps down to the longest length the tier and key allow
// SimilarOptions = SubmitOptions & { clientToken?; telegramUser? } — clientToken honoured from server 2.15.7 (SDK ≥ 3.7.0)
```

`SubmitOptions`: `{ wait? (default true), intervalMs? (default 2000),
timeoutMs? (default 900000; 3600000 for a video job, 3.9.0), signal? }` — same defaults for `WaitOptions`.

Scopes: every submit needs `generate`; waiting reads `GET /v1/queue/:id` and `GET /v1/creations/:id`, so
`wait: true` needs `read` too. A submit is never retried. While waiting, a status read that fails for a moment
(network, 429, 5xx) is read again until `timeoutMs`; once the submit is accepted, every error carries the job's
`queueId` (`err.queueId`, also in `err.details`) — a `TimeoutError` at the deadline, a `ScopeError` for a key
without `read`, an `ABORTED` abort. The job exists and may be charged: collect it with `queue.waitFor`, never submit
it again (SDK ≥ 3.7.0).

A duplicate submit (the same `clientToken`, or the same body within ~5 s) answers 409 `IDEMPOTENT_RETRY` with the
first job's `queueId` (your own only; server 2.15.7+). With `wait: true` and your own `clientToken` the SDK follows
that job and resolves with it — charged once, its `costUsd` and `quality`; without a token (SDK ≥ 3.7.1), or with
`wait: false`, the `ValidationError` carries `err.queueId` (SDK ≥ 3.7.0). Several identical generations at once need a
distinct `clientToken` each. A completed job's status carries its `creation`, which the wait uses instead of a second request.

```ts
interface ImageParams {
  prompt: string;
  imageModel?: 'default' | 'next';   // leave unset · 'next' = the channel kept for the next engine (see me().modelChannels)
  refCreationIds?: string[];     // ≤6 references kept natively (each adds a surcharge)
  style?; quality?; aspectRatio?; width?; height?; negativePrompt?; enhanced?; allowNSFW?; clientToken?;
  // quality: an allowed id of me().qualities.image, or 'auto' · negativePrompt: applied at every preset
}
interface RefParams {
  tool: 'character-ref' | 'style-transfer' | 'smart-edit';   // 'face-ref' merged into 'character-ref' (3.0.0)
  refCreationIds?: string[];     // ≤6 identity refs (character; face photos lock the face) · ≤6 style sources ·
                                 // smart-edit: refs[0] = the image to EDIT, ≤6 total · required (400 REFS_REQUIRED)
                                 // except character-ref through a registered community bot key
  prompt?; quality?; aspectRatio?; width?; height?; allowNSFW?;
  extractionDirective?;          // style-transfer only, default 'style'
  clientToken?;
}
interface WallpaperParams {
  inputCreationId: string;       // the creation to expand/resize
  dimension: string;             // 'standard' | 'photo' | 'widescreen' | 'ultrawide' (landscape, each priced);
                                 // also 'square', 'portraitphoto', 'portraitstandard', 'portraitwidescreen',
                                 // 'phonefullscreen' at the 'standard' price; any other id: 400 INVALID_DIMENSION
                                 // (message, allowed), uncharged · quality is forced to Ultra (wallpaper keeps its own engine)
  refCreationIds?: string[];     // ≤3 extra soft-conditioning refs
  prompt?; allowNSFW?; clientToken?;
}
interface VideoParams {
  prompt: string; inputCreationId: string;
  videoModel?: 'default' | 'next';   // leave unset · 'next' = the channel kept for the next engine (see me().modelChannels)
  duration?;                     // exact seconds: one value of me().videoDurations (else 400 INVALID_DURATION); default 5
  refCreationIds?: string[];     // ≤6 references after the first frame (each adds a surcharge)
  aspectRatio?;                  // 'auto' (the first frame's ratio, default) or a ratio
  audioCreationId?: string;      // an uploaded MP3 (uploads.audio) as the audio reference — counts as one more reference
  audioUse?: 'music' | 'voice';  // soundtrack / sound design (default) · a voice sample the speaking character follows
  quality?; style?; enhanced?; allowNSFW?; clientToken?;   // quality: an allowed id of me().qualities.video · enhanced: TIXI on style 'raw' (other styles always run TIXI) · empty prompt on 'raw' / 'auto': runs the 'action' style
  frameInterpolation?;           // @deprecated (3.2.0), not sent since 3.3.1: the preset sets the frame rate (24 fps, 48 on max / ultra / ultimate)
}
```

Reference caps are strict — exceeding a tool's cap rejects with a 400
`TOO_MANY_REFS` (carrying `max` and `got`) before anything is charged.

## `client.queue`

```ts
queue.get(queueId: string, signal?): Promise<QueueState>                 // scope read
queue.getMany(queueIds: string[], signal?): Promise<QueueBatch>          // scope read · ≤ 50 ids (SDK ≥ 3.7.0, server 2.15.7+)
queue.waitFor(queueId: string, opts?: WaitOptions): Promise<QueueState>  // scope read · resolves on any terminal status
queue.cancel(queueId: string, signal?): Promise<{ queueId, status: 'cancelled' }>   // scope generate
```

`cancel` only works while the item is still **pending** — the charge is
refunded and the queue slot released. Once a worker picked it up the server
answers 409 `NOT_PENDING` (current status in `details.status`).

`waitFor` reads the status every `intervalMs`; a read that fails for a moment (network, 429, 5xx) is read again at
the next tick, and past `timeoutMs` it throws `TimeoutError` with the `queueId` while the job keeps running. A
refusal that will not pass by waiting (404 `QUEUE_ITEM_NOT_FOUND`, a revoked key, an abort) throws at once, with the
`queueId` in `details` (SDK ≥ 3.7.0).

```ts
interface QueueBatch { items: QueueState[]; missing: string[] }   // items in the order asked; missing = unknown or not yours
```

`getMany` reads up to 50 jobs in one `GET /v1/queue?ids=…` (duplicates count once). 400 `QUEUE_IDS_REQUIRED` (no
id), `TOO_MANY_QUEUE_IDS` (`max`, `got`), `INVALID_QUEUE_ID` (`queueId`) — `ValidationError`s. Like every read it is
retried on 429 / 5xx.

## `client.creations`

```ts
creations.list(opts?: ListOptions): Promise<CreationPage>
creations.random(opts?: RandomOptions): Promise<Creation | null>   // ONE uniform sample, same filters, no paging
creations.feed(opts?: FeedOptions): Promise<FeedPage>              // the cross-user public feed
creations.get(ref: CreationRef, signal?): Promise<Creation>
creations.clone(ref, signal?): Promise<Creation>                   // byte-identical duplicate (images only)
creations.move(ref, target: string | null, signal?): Promise<{ creationId, folderId, previousFolderId? }>  // 'root'|null = detach · previousFolderId: where it was (undo)
creations.trash(ref, signal?): Promise<{ creationId, trashed }>
creations.restore(ref, signal?): Promise<{ creationId, trashed }>
creations.delete(ref, signal?): Promise<{ creationId, deleted }>          // must be trashed first
creations.publish(ref, signal?): Promise<{ creationId, isPublicShared }>
creations.unpublish(ref, signal?): Promise<{ creationId, isPublicShared }>

creations.like(ref, liked: boolean, signal?): Promise<{ liked, likeCount, changed }>  // idempotent SET
creations.flagNsfw(ref, signal?): Promise<{ nsfwFlagged: true, nsfwManual, nsfwRate }>
creations.explainNsfw(ref, signal?): Promise<{ explanation, cached, nsfwRate?, nsfwThreshold }>
creations.scoreFaceRef(ref, signal?): Promise<{ score, scoredAt?, cached }>
creations.scoreCharacterRef(ref, signal?): Promise<{ score, scoredAt?, cached }>
creations.reorder(creationIds: string[], signal?): Promise<{ reordered }>             // ≤1000 ids
creations.batch(action: 'trash'|'untrash'|'delete', ids: string[], signal?)
  : Promise<{ action, requested, processed, skipped }>                                // ≤1000 ids
```

```ts
interface ListOptions extends CreationFilterOptions {
  limit?: number;        // 1..100, default 20
  page?: number;         // 1-based offset paging
  beforeDate?: string;   // cursor — prefer it for deep walks
}
interface CreationFilterOptions {  // shared by list + random
  // modes — mutually exclusive:
  folderId?: string;               // 'root' = ungrouped root
  trashed?: boolean;               // the trash (default listing only)
  activity?: CreationActivity;     // studio fixed collections
  smart?: string;                  // 'faces'|'videos'|'crop'|'alpha'|'favorites'
  sharedFolderId?: string;         // a folder shared WITH you
  groupId?: string;                // a folder group — every folder filed in it (your own groups)
  // cross-cutting filters — compose with any mode:
  search?: string;                 // whole-word AND; trailing * = prefix; ≤128 chars / 8 tokens
  sort?: CreationSort;
  ratioFilter?: RatioBucket | string;  // 'square'|'landscape'|'portrait', or a comma set
  from?: string | number;          // ISO or epoch ms
  to?: string | number;
  hideFiled?: boolean;             // history/uploaded/likes/sdk/mcp/tg lenses only
  usedRef?: CreationRef;           // creations BUILT FROM this one (refs + lineage)
  likeFilter?: LikeFilter;         // the KEY OWNER's likes, any mode, shared folders included (SDK ≥ 3.1.0)
  mediaKind?: MediaKind;           // 'image' (GIFs included) | 'video' (clips) | 'audio' (MP3 uploads) (SDK ≥ 3.1.0)
  blockNsfw?: boolean;             // hide NSFW rows on this call — sends blockNSFW=1 (SDK ≥ 3.1.0)
  signal?: AbortSignal;
}
type CreationActivity = 'all'|'history'|'uploaded'|'likes'|'public'|'trash'|'sdk'|'mcp'|'tg'|'portfolio'
  |'communityuploads'|'communitycreations'   // tg: made through the official Telegram bot · community*: your community bot's members (SDK ≥ 3.7.0)
type CreationSort = 'newest'|'oldest'|'updated'|'size-desc'|'size-asc'|'type-asc'|'type-desc'
type LikeFilter = 'liked'|'unliked'
type MediaKind = 'image'|'video'|'audio'
type RandomOptions = CreationFilterOptions   // no paging — samples the whole filtered collection
interface FeedOptions { limit?; page?; includeNsfw?; signal? }   // limit 1..48 default 24; page 1-based ≤1000
```

Combining two modes (or `trashed` with anything but the default listing)
rejects with 400 `CONFLICTING_FILTERS`. `random` draws images and videos only:
on the trash or with `mediaKind: 'audio'` it rejects with 400
`RANDOM_NOT_SUPPORTED`; passing `random` to `list` is rejected client-side
with the same code — `list` always returns a page. An unknown `likeFilter` /
`mediaKind` rejects with 400 `INVALID_LIKE_FILTER` / `INVALID_MEDIA_KIND`.

`flagNsfw` is owner-only (safe → NSFW escalation). `explainNsfw` and the two
ref scores are cached on the row: the first call burns a vision-LLM pass
(hence the `generate` scope), repeats are free.

Scopes: `list`, `random`, `feed`, `get` need `read`; `clone`, `move`, `trash`, `restore`, `delete`, `like`,
`flagNsfw`, `reorder`, `batch` need `manage`; `publish` / `unpublish` need `publish`; `explainNsfw`,
`scoreFaceRef`, `scoreCharacterRef` need `generate`. `trash`, `restore`, `publish`, `unpublish` and `like` are
idempotent: repeating one changes nothing.

## `client.folders`

```ts
folders.list(arg?: AbortSignal | FolderListOptions): Promise<FolderPage>
folders.create(input: { title, description?, groupId? }, signal?): Promise<Folder>   // max 500 folders
folders.update(folderId, patch: FolderPatch, signal?): Promise<Folder>
folders.delete(folderId, opts?: { trashContents?, signal? }): Promise<{ folderId, deleted }>

folders.groups.list(arg?: AbortSignal | { sort?: FolderSort; signal? }): Promise<FolderGroup[]>   // sidebar (index) order by default
folders.groups.create(input: string | { title; color? }, signal?): Promise<FolderGroup>          // max 100 groups
folders.groups.update(groupId, patch: { title?; color? }, signal?): Promise<FolderGroup>         // SDK ≥ 3.7.0
folders.groups.rename(groupId, title, signal?): Promise<FolderGroup>
folders.groups.remove(groupId, signal?): Promise<{ groupId, deleted }>  // detaches member folders only

interface FolderListOptions { limit?; beforeDate?; sort?: FolderSort; signal? }
type FolderSort = 'index' | 'date-desc' | 'date-asc' | 'name-asc' | 'name-desc' | 'update-desc'   // an unknown value = index
interface FolderPatch {
  title?: string;
  description?: string;
  groupId?: string | null;           // string = move into a group, null = detach
  posterCreationId?: string | null;  // string = pin as poster, null = clear
  isFavorite?: boolean;              // star/unstar in the sidebar
}
interface FolderGroup { groupId; title; sortIndex?; collapsed?; color?: FolderColor; createdAt?; updatedAt? }   // color: SDK ≥ 3.7.0, server 2.15.7+; absent when none
// FolderGroupInput { title; color? } · FolderGroupPatch { title?; color? } · FolderGroupListOptions { sort?; signal? }
// FolderColor = 'violet' | 'indigo' | 'blue' | 'sky' | 'teal' | 'green' | 'amber' | 'orange' | 'pink' | 'red' (else 400 INVALID_COLOR)
```

`list` returns a page (newest first by default, `limit` 1..100 default 20) —
paginate with `nextBeforeDate`. The cursor is only emitted for the default and
`date-desc` orderings: `beforeDate` filters on the creation date, so any other
`sort` is honoured but comes back without `nextBeforeDate` — raise `limit`
instead. The bare-`AbortSignal` call form (`folders.list(signal)`) still works.
Hitting a cap answers 409 `FOLDER_LIMIT_REACHED` / `GROUP_LIMIT_REACHED`. Titles are 1..40 characters (400
`INVALID_TITLE`). `list` / `groups.list` need `read`; every other folder call needs `manage`. Deleting a folder pauses
the Studio tasks that watch it or save into it (`FOLDER_GONE`) and never edits a workflow.

## `client.artisticStyles`

```ts
artisticStyles.list(signal?): Promise<ArtisticStyle[]>   // { artisticStyleId, title, blurb?, thumbnailCreationId?, thumbnailCdnId?, thumbnailCdnExt? }
```

Read scope. The curated styles available to `generate.artisticStyle`; fetch a
vignette's bytes with `cdn.fetch(style.thumbnailCdnId)`.

## `client.uploads`

```ts
uploads.image(input: UploadInput): Promise<Creation>
uploads.audio(input: UploadInput): Promise<Creation>   // an MP3 (5 min max, from Explorer, like video) → the audio reference of a clip
uploads.checkDuplicate(md5: string, folderId?: string, signal?): Promise<DuplicateCheck>

interface UploadInput {
  path?; data?: Uint8Array|ArrayBuffer|Blob; base64?;   // exactly one source
  filename?; contentType?;
  croppedFromCreationId?;   // record as a CROP of a creation you own   ─┐ mutually
  erasedFromCreationId?;    // record as an ERASE edit                  ─┘ exclusive
  targetFolderId?;          // file the upload into this folder (writable only)
  sceneDescription?: boolean;   // caption the scene, outfit and pose rather than the pictured subject (a context image for character-ref)
  signal?;
}
interface DuplicateCheck { duplicate: boolean; existingCreationId: string | null; folderId: string | null }
```

`checkDuplicate` is an advisory pre-flight (scope `read`): the upload itself
still re-checks, so treat a `false` as a hint, not a lock. A `targetFolderId`
you can't write to answers 403 `INVALID_FOLDER` and nothing is kept. `image` and `audio` need the `generate` scope
and get at least 180 s before timing out (a longer client `timeoutMs` wins).

## `client.stats`

```ts
stats.overview(signal?): Promise<StatsOverview>       // storage, counters, streak, smart counts, per-tool recents
stats.generations(opts?: { days?: 30 | 90; signal? }): Promise<StatsGenerations>
stats.top(signal?): Promise<StatsTop>                 // most-used refs (+ suggested config), styles, keywords
```

All three need only the `read` scope. `overview` and `top` are cache-backed —
their `cache: { computedAt, ageSeconds, stale }` says how fresh the numbers
are, and `stale: true` means a background refresh was kicked (re-fetch shortly).
`generations` is a live aggregate memoized ~60 s per window; any `days` other
than 30 or 90 is a 400. See [Stats & Wallet](Stats-and-Wallet).

## `client.finance`

```ts
finance.wallet(signal?): Promise<FinanceWallet>              // tokens, creditUsd, tier, pending flags
finance.tier(signal?): Promise<AccountTier>                  // effective tier + the 4 legs it's the max of
finance.lock(signal?): Promise<WalletLockStatus>             // 'none' | 'active' | 'expiring-soon'
finance.transactions(opts?: { limit?, page?, signal? }): Promise<TransactionPage>   // page 0-based; limit 5..50
finance.balanceHistory(opts?: { limit?, signal? }): Promise<BalanceHistory>         // limit = DAYS 7..365, default 90
finance.creditHistory(opts?: { limit?, signal? }): Promise<CreditHistory>           // limit = DAYS 7..365, default 90
finance.creditSources(opts?: { days?, signal? }): Promise<CreditSources>            // days 1..365, default 30
finance.tokenPrice(signal?): Promise<TokenPrice>             // scope `read`; 503 PRICE_UNAVAILABLE when no cache
finance.tiers(signal?): Promise<TierInfo[]>                  // scope `read`; the public tier catalogue
```

Everything here is **read-only** and (except `tokenPrice` / `tiers`) requires
a key minted with the opt-in `finance` scope — money mutations don't exist on
the API-key surface at all. See [Stats & Wallet](Stats-and-Wallet).

## `client.chats`

Opt-in `chats` scope (`read` to list / read, `manage` to organise). Never writes a message. See [TIXI chats](TIXI-Chats).

```ts
chats.list(opts?: ChatListOptions): Promise<ChatPage>                 // search, chatFolderId ('none'), favorite, mode, excludeNsfw, trashed, sort, limit, page
chats.get(chatId, opts?: ChatReadOptions): Promise<ChatThread>        // before | from, limit (1..100, default 30), maxChars (0 = full)
chats.update(chatId, { title?, favorite? }, signal?): Promise<Chat>
chats.move(chatId, chatFolderId | null, signal?): Promise<{ chat, previousChatFolderId }>
chats.trash(chatId, signal?) / chats.restore(chatId, signal?): Promise<Chat>
chats.delete(chatId, signal?): Promise<{ chatId, deleted: true }>     // from the trash only
chats.restoreMany(chatIds, signal?): Promise<{ restored, chats }>
chats.purge({ chatIds?, olderThanDays?, signal? }): Promise<{ deleted, chatIds }>
chats.emptyTrash(signal?): Promise<{ deleted }>
chats.folders.list(signal?): Promise<{ folders: ChatFolder[], max }>
chats.folders.create({ title, color? }, signal?) / update(id, { title?, color?, sortIndex? }, signal?): Promise<ChatFolder>
chats.folders.reorder(ids, signal?): Promise<ChatFolder[]>
chats.folders.delete(id, { items?: 'keep' | 'trash', signal? }): Promise<ChatFolderDeleteResult>
```

## `client.studio`

Opt-in `studio` scope (`read` / `manage` / `generate`). Never creates or edits a workflow graph. See [Studio](Studio).

```ts
studio.workflows.list(opts?): Promise<StudioWorkflowPage>             // workflowFolderId ('none'), favorite, search (q), sort, trashed, limit, page
studio.workflows.get(workflowId, signal?): Promise<StudioWorkflowDetail>   // boxes, inputs, issues, task, activeRunId, recentRuns
studio.workflows.update(workflowId, { title?, favorite?, locked? }, signal?): Promise<StudioWorkflow>
studio.workflows.move(workflowId, workflowFolderId | null, signal?): Promise<StudioWorkflow>
studio.workflows.trash / restore(workflowId, signal?): Promise<StudioWorkflow>
studio.workflows.delete(workflowId, signal?): Promise<{ workflowId, deleted: true }>
studio.workflows.batch('trash' | 'restore' | 'delete', workflowIds, signal?): Promise<{ done, failed }>
studio.workflows.emptyTrash(signal?): Promise<{ deleted }>

studio.runs.quote(workflowId, { inputs?, force?, signal? }?): Promise<StudioQuote>      // free
studio.runs.run(workflowId, { inputs?, force?, revision?, maxCostUsd?, signal? }?): Promise<StudioRun>
studio.runs.get(runId, signal?): Promise<{ run: StudioRun, gate }>
studio.runs.list({ workflowId?, active?, limit?, before?, signal? }?): Promise<{ runs, gate }>
studio.runs.waitFor(runId, { intervalMs?, timeoutMs?, signal? }?): Promise<StudioRun>   // default 3 s / 60 min (3.9.0); a read that fails for a moment is read again
studio.runs.cancel(runId, signal?): Promise<StudioRun>
studio.runs.resume(runId, { maxCostUsd?, signal? }?): Promise<StudioRun>

studio.tasks.list({ workflowId?, signal? }?): Promise<{ tasks, limits }>
studio.tasks.get(taskId, signal?): Promise<StudioTask>
studio.tasks.create({ workflowId, trigger, title?, enabled? (default true), inputBoxId?, inputs?, dailySpendCapUsd? }, signal?): Promise<StudioTask>
studio.tasks.update(taskId, { title?, enabled?, trigger?, inputBoxId?, inputs?, dailySpendCapUsd? }, signal?): Promise<StudioTask>
studio.tasks.delete(taskId, signal?): Promise<{ taskId, deleted: true }>

studio.folders.*   // like chats.folders, with workflowFolderId
```

## `client.cdn`

```ts
cdn.url(ref: CdnRef, transform?: CdnTransform): string
cdn.fetch(ref: CdnRef, arg?: CdnFetchArg): Promise<CdnAsset>   // { bytes, contentType, ext }
cdn.download(ref, opts?: DownloadOptions): Promise<string | CdnAsset>
cdn.toBlob(ref, arg?: CdnFetchArg): Promise<Blob>
cdn.toDataUrl(ref, arg?: CdnFetchArg): Promise<string>

interface CdnTransform {
  width?: number;      // → ?w — target width in px
  height?: number;     // → ?h — target height in px
  maxSide?: number;    // → ?s — longest edge in px, aspect ratio preserved
  watermark?: boolean; // → ?watermark=1 — the 2DAI watermark, bottom right (images and video frames)
}
interface CdnFetchOptions extends CdnTransform { signal?: AbortSignal }
interface DownloadOptions extends CdnTransform { savePath?: string; signal?: AbortSignal }
type CdnFetchArg = AbortSignal | CdnFetchOptions
```

The resize happens on the CDN, before the bytes are sent — nothing is decoded
client-side, so a preview costs a fraction of the transfer. `maxSide` on its own
scales the longest edge and keeps the aspect ratio; `width` / `height` target
those axes specifically and may crop. `watermark: true` overlays the 2DAI watermark, bottom right (see
[Downloading](Downloading#watermark)). Non-finite or non-positive values throw
`ApiError('INVALID_TRANSFORM')` locally, before any request goes out; valid ones
are rounded to whole pixels. `fetch` / `toBlob` / `toDataUrl` still accept a bare
`AbortSignal` as their second argument, so pre-transform code keeps working; pass
`{ …transform, signal }` to combine the two. `download` composes the same way —
`savePath` plus a transform writes a resized file. Every download is a GET, retried on 429 / 5xx like any read (a
busy file store, a watermark that could not be applied this time — see
[Downloading](Downloading#busy-answers-and-retries)).

## Core types

```ts
interface Account {
  userId; username?; creditUsd; tier; canDisableWatermark?; key: KeyContext;
  quality?: { ultraImage; ultraVideo; ultimateImage; ultimateVideo };   // tier-gated caps on the default channel's ladder (SDK ≥ 2.5.4)
  qualities?: { image: QualityPreset[]; video: QualityPreset[]; videoNext?: QualityPreset[]; imageNext?: QualityPreset[] };   // per channel, the presets of its engine with `allowed` + `recommended`; *Next empty while next is closed
  videoDurations?: VideoDurationOption[]; defaultVideoDuration?          // VideoDurationOption { value; label; locked; recommended? }: exact seconds, tier lock resolved; default 5 s
  canUseVideo?;                                                          // video open to the tier (from Explorer)
  canUseImageNext?;                                                      // the image next channel open to the tier and the key (SDK ≥ 2.8.0)
  videoDurationsNext?: VideoDurationOption[]; defaultVideoDurationNext?  // the next channel; [] / absent while closed
  modelChannels?: { video: { default; next }; image: { default; next } }  // engine id behind each channel ('gen8'), null = closed
  modelLabels?: { video: { default; next }; image: { default; next } }    // ModelLabel { engine; family; label } per channel, null = closed (SDK ≥ 3.2.0)
  channels?: { video: { default: AccountVideoChannel | null; next }; image: { default: AccountImageChannel | null; next } }   // what the engine behind each channel takes, null = closed (SDK ≥ 3.4.0, server 2.9.0); the flat keys above carry the same arrays
  promptMaxChars?; promptMaxCharsNext?: { tier; max }                   // the prompt cap of the tier (1,500 → 20,000), and the tier that raises it
  links?: PlatformLinks                                                  // the 2DAI links, absolute https (SDK ≥ 3.5.0)
  studio?: StudioAccount                                                 // key with the studio scope, no policy (SDK ≥ 3.6.0)
  styles?: { image: StyleInfo[]; video: StyleInfo[] }                    // the style ids generate.image / generate.video accept (SDK ≥ 3.8.0, server 2.16.1+)
}
interface StyleInfo { id; name; description }                             // pass id as `style`; 'auto' is accepted too · exported since 3.8.3 (before: NonNullable<Account['styles']>['image'][number])
interface PlatformLinks { website; terms; privacy; socials: SocialLink[] }   // https://www.2dai.io, …/terms (Terms of Use), …/privacy
interface SocialLink { id; name; description; url }                    // telegram, x, instagram, youtube, reddit, tiktok, in the site's order
interface QualityPreset { id; name; description; outputFps?; allowed; recommended }   // exported (SDK ≥ 3.7.0) · outputFps: video presets only, 24 or 48 (SDK ≥ 3.8.3)
interface AccountChannelBase { engine; family; label; displayName?; allowed; qualities: QualityPreset[];
  refs: { max; firstFrame? }; negativePrompt; traits? }
interface AccountImageChannel extends AccountChannelBase {}            // Gen8 images: refs.max 6
interface AccountVideoChannel extends AccountChannelBase { durations: VideoDurationOption[]; defaultDuration;
  audio: { output; reference; uses: ('music'|'voice')[] }; aspectRatios; outputFps }   // Gen8 video: refs { max: 7, firstFrame: true } = the first frame + up to 6 refCreationIds, sound, 24 fps (48 on max / ultra / ultimate: QualityPreset.outputFps)
interface KeyContext { keyId; label; scopes: Scope[]; spendLimitUsd: number|null; spentUsd; modelChannels?: ('default'|'next')[];
  maxQuality?; maxVideoQuality?; maxVideoDurationSec? }   // modelChannels: the channels this key's policy may submit to (absent = every channel); the max* ceilings of a key policy (SDK ≥ 3.2.0; maxVideoQuality is high at most for a bot key and for the Telegram bots): above them 403 KEY_POLICY_QUALITY / KEY_POLICY_DURATION, while 'auto' and similar are brought under them
type Scope = 'read' | 'generate' | 'manage' | 'publish' | 'finance' | 'chats' | 'studio'

interface QueueTicket { queueId; status: QueueStatus; quality?; duration?; costUsd? }   // quality: the resolved preset · duration: a video job's queued length (3.2.0) · costUsd present when a charge applied
interface QueueState { …; videoModel?: 'default' | 'next'; imageModel?: 'default' | 'next'; videoEngine?; imageEngine? }   // the channel submitted on, and the engine that renders it
interface ApiErrorBody { error?; message?; [key: string]: unknown } // raw parsed error payload (err.details)
class ApiError { code; httpStatus; message; details; category?; termsUrl?; queueId? }   // category / termsUrl: set on a moderation refusal (SDK ≥ 3.5.0), termsUrl always absolute · queueId: the generation an error is about, set once a submit was accepted (SDK ≥ 3.7.0)

interface GenerationResult extends Creation { queueId; costUsd? }
interface Creation {
  creationId; prompt?; description?; toolKind?; style?; quality?; aiModel?;   // aiModel: the versioned model ('gen8.3'; older rows 'gen7.2' / 'gen8.0' / 'gen8.1' / 'gen8.2'; wallpaper-resize keeps its own engine's)
  videoModel?: 'default' | 'next'; imageModel?: 'default' | 'next';          // the channel the row was submitted on (SDK ≥ 2.8.0)
  videoEngine?; imageEngine?;                                                 // the engine that rendered it ('gen8') — classify history by this (SDK ≥ 3.2.0)
  cdnId?; downloadUrl?; width?; height?; isUploaded?; source?;
  mediaKind?: 'image' | 'video' | 'audio'; duration?; hasAudio?;   // duration in seconds (clips and audio uploads); hasAudio: a clip with sound or an audio upload
  isCloned?; clonedFromCreationId?;         // single-creation fetches only
  folderId?; inTrash?; isPublicShared?;     // owner rows
  likes?; isLiked?; isOwner?;               // likes = total count; isLiked = the CALLING account
  nsfwFlagged?; nsfwRate?; username?;       // username on feed / shared-folder rows
  creationDate?; raw?
  // source: 'web' | 'sdk' | 'mcp' | 'api' | 'bot' — creation origin (SDK ≥ 2.0.1); imported rows: 'legacy' | 'gen6'
}
interface QueueState { queueId; status; quality?; videoModel?; imageModel?; videoEngine?; imageEngine?; costUsd?; creationId?; cdnId?; downloadUrl?; error?; errorCode?; errorMessage?; createdAt?; startedAt?; completedAt?; creation?: Creation }
// creation (SDK ≥ 3.7.0, server 2.15.7+): on a completed job whose creation is still yours, exactly what creations.get returns.
// startedAt (SDK ≥ 2.8.0, server ≥ 2.5.0): when a worker picked the job up — absent while it still waits; with createdAt it gives the elapsed render time of a long clip.
// errorCode / errorMessage (SDK ≥ 2.5.6): machine code + readable sentence on failed / timeout / expired jobs;
// error stays the raw outcome string. GenerationFailedError exposes the same errorCode / errorMessage getters.
type QueueStatus = 'pending'|'pendingCharge'|'processing'|'completed'|'failed'|'cancelled'|'dismissed'|'timeout'|'expired'
// the exported type also keeps 'inProgress' so older code compiles; the server never sends it

interface Folder { folderId; title?; description?; icon?; kind?; isPublicShared?; isShared?; posterCreationId?; groupId?; isFavorite?; createdAt?; updatedAt?; raw? }
interface CreationPage { creations: Creation[]; page?; limit?; count?; nextBeforeDate? }  // count = rows in THIS page
interface FeedPage     { creations: Creation[]; page; limit; hasMore }
interface FolderPage   { folders: Folder[]; nextBeforeDate? }
type CdnRef = string | { cdnId?; outputCdnId?; downloadUrl? }
type CreationRef = string | { creationId? }

type AspectRatio = '1:1'|'16:9'|'21:9'|'9:16'|'4:3'|'3:4'|'3:2'|'2:3'|'9:19.5'
```

The stats and finance payload types (`StatsOverview`, `StatsGenerations`,
`StatsTop`, `FinanceWallet`, `AccountTier`, `WalletLockStatus`,
`TransactionPage`, `BalanceHistory`, `CreditHistory`, `CreditSources`,
`TokenPrice`, `TierInfo`) are all exported too — their fields are listed in
[Stats & Wallet](Stats-and-Wallet).

See [Error Handling](Errors) for the full error class table.
For the underlying HTTP endpoints (any language), see [REST API](REST-API).
