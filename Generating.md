# Generating

All generation goes through an async queue. By default the SDK **polls to
completion** and resolves the finished creation; pass `{ wait: false }` to get
the queue ticket immediately. Submitting needs the `generate` scope; waiting reads the queue, so it needs `read`
too. The charge happens when the server accepts the submit — see [A paid job is never lost](#a-paid-job-is-never-lost).

## Images

```ts
const gen = await client.generate.image({
  prompt: 'a neon city street after rain, cinematic',
  aspectRatio: '16:9',
  // style + quality default to 'auto' — the server picks by your tier
});
// gen: { creationId, cdnId, downloadUrl, width, height, costUsd, queueId, ... }
```

Parameters (`ImageParams`):

| Field | Notes |
|---|---|
| `prompt` | required |
| `imageModel` | leave it unset (`'default'`); `'next'` is kept for the next engine — see [Channels](#channels-and-engines) |
| `style` | a style id of `me().styles.image` (SDK ≥ 3.8.0), or `'auto'` (default: the server picks one from the prompt) |
| `quality` | quality id (see [Presets](#presets)), or `'auto'` (default). Every preset above `normal` is tier-gated — see [Tiers](#tiers); `me().qualities.image` lists what the account may submit and flags the recommended one (`max`) |
| `aspectRatio` | `'1:1'`, `'16:9'`, `'21:9'` (ultrawide), `'9:16'`, `'4:3'`, `'3:4'`, `'3:2'`, `'2:3'`, `'9:19.5'` (phone full screen) |
| `width` / `height` | explicit dims (override `aspectRatio`) |
| `negativePrompt` | things to avoid — optional; applied at every preset |
| `enhanced` | rewrite the prompt with TIXI first — see [Prompt enhancement](#prompt-enhancement-tixi) |
| `allowNSFW` | opt in where your account permits |
| `refCreationIds` | references kept natively: up to 6 (strict — `TOO_MANY_REFS`); each adds a surcharge (+7 % of the preset) |

### Channels and engines

`generate.image` and `generate.video` run on the **default channel**, served today by the **Gen8** engines —
`me().modelChannels` gives the engine id per channel (`'gen8'`), `me().modelLabels` its display name (`Gen8.3`).
Every rule of a channel (presets, lengths, reference caps, sound, price) follows the engine behind it, so read
them from `me()` rather than assuming them.

`next` (`imageModel: 'next'`, `videoModel: 'next'`) is kept for the next engine. The next channel closed on
2026-11-11: it answers 400 `IMAGE_MODEL_UNAVAILABLE` / `VIDEO_MODEL_UNAVAILABLE`, uncharged, with a `message` that
says what to send instead, until an engine opens it (see `me().modelChannels`). Leave both parameters unset.

The Gen8 image engine keeps up to **6** `refCreationIds` natively (characters, products, places that stay
recognisable), renders legible text in the picture and honours long, literal prompts — describe the scene plainly
rather than in keyword lists, and refer to each reference by what it shows ("the singer with the red braids"), never
by its position ("the second reference"). Each preset is priced on render time and every reference adds a
surcharge — `costUsd` on the ticket is the truth. Finished creations are stamped `aiModel: 'gen8.3'` and
`imageEngine: 'gen8'`.

```ts
const poster = await client.generate.image({
  prompt: 'a concert poster titled "NEON TIDE": the singer with the red braids on the neon-lit festival stage, bold white typography, rain and neon',
  refCreationIds: [singer.creationId, venue.creationId],   // ≤6, kept recognisable
  quality: 'auto',                                         // or an allowed id of me().qualities.image
  aspectRatio: '2:3',
});
```

### Presets

The same six preset ids serve images and video. Their descriptions come from `me().qualities` (`description`), which
stays the reference; at the time of writing:

| Preset | Images | Video |
|---|---|---|
| `fast` | Quickest render — for drafts, layout tests and cheap iterations | Quickest render with sound — for testing scenario and camera ideas |
| `normal` | Standard resolution — social posts and moodboards | Standard clip for previews and social drafts |
| `high` | Higher resolution than Normal — more detail, longer render | **Recommended** · cleaner motion and clean sound — the best balance of detail and render time |
| `max` | **Recommended** · clean, detailed images finished with a model upscale — the best balance of quality and price | Sharper frames and finer detail, finished with a model upscale — longer render |
| `ultra` | More sampling steps than Max, then a model upscale — cleaner edges and textures for prints | More sampling steps than Max, then a model upscale — sharp frames with cleaner motion, slower render |
| `ultimate` | Highest resolution and the most detail available, finished with a model upscale — for final masters | Highest resolution and the most detail available, finished with a model upscale — final masters, longest wait |

`max`, `ultra` and `ultimate` render in two passes on both images and video: the render, then a model upscale.

### Tiers

Presets and video lengths open by tier. `me().qualities` and `me().videoDurations` resolve them for the calling
account — read them instead of this table, which is the reference at the time of writing:

| Tier | Image presets | Video presets | Video lengths |
|---|---|---|---|
| Guest | `fast`, `normal` | — (no video) | — |
| Explorer | + `high` | `fast` | 1, 5 s |
| Holder | + `max` | + `normal` | + 8 s |
| Believer | + `ultra` | + `high` | + 10 s |
| Supporter | + `ultimate` | `fast`, `normal`, `high` | + 12 s |
| Founder | every preset | + `max`, `ultra`, `ultimate` | + 15, 17, 20 s |

Recommended: `max` for images, `high` for video, 5 s clips (the default length). `quality: 'auto'` picks within the
tier — images: `normal` for a Guest, `high` for an Explorer, from Holder a weighted draw over `max` / `ultra` /
`ultimate` among the presets the tier opens; video: `high` when the tier opens it, else the best of `normal` /
`fast`, never `ultra` / `ultimate`. A preset above the tier is a 403 `QUALITY_NOT_ALLOWED_FOR_TIER` and a length
above it a 403 `INSUFFICIENT_TIER`, both naming the tier that opens it, before any charge (a
[`similar`](#generate-similar) steps down instead). The reference tools
below follow the image column.

### Prompt enhancement (TIXI)

`enhanced: true` sends your prompt through **TIXI**, the 2DAI prompt agent, before
it reaches the image model. TIXI is an LLM that expands a short brief into a full
image-gen prompt: camera, lens and lighting, composition and framing, style
anchoring, and — importantly — it groups related details together, because
scattering them through the prompt is what makes image models produce anatomy
errors.

```ts
// "a warrior" comes back as a paragraph describing a specific scene
const gen = await client.generate.image({ prompt: 'a warrior', enhanced: true });
console.log(gen.prompt);            // still "a warrior" — what you sent
console.log(gen.raw?.finalPrompt);  // what TIXI wrote
```

It costs about 2 s of extra latency and nothing in credit. Reach for it on short
or vague briefs; leave it off when you have already written a precise prompt and
want it honoured verbatim.

Worth knowing: `enhanced` is not a global switch. **character-ref** and
**wallpaper-resize** always run TIXI — their directives are built around it,
so the flag is redundant there. On **`generate.video`** it only matters with
`style: 'raw'`: every other video style (and `'auto'`) runs TIXI anyway, because
the style's guidance only exists through that rewrite (see [Video](#video)).

### Aspect ratios

The `aspectRatio` sugar maps to sensible ~1MP dimensions (all multiples of 16).
Pass explicit `width`/`height` for any other ratio. On the Gen8 image engine they set the shape only: the preset
decides the output resolution.

## Content rating

Every output is rated by the platform's classifier and the creation carries the result:
`nsfwRate` (one of 0, 0.4, 0.6, 0.8, 0.99, 1) and `nsfwFlagged` (true from 0.8 up). An older creation may carry another
value under 0.8 (an earlier classifier).

| `nsfwRate` | Tier | What it means for the creation |
|---|---|---|
| 0 / 0.4 / 0.6 | SFW / SFW 13+ / Suggestive | nothing changes |
| 0.8 / 0.99 | Near-nude / Adult NSFW | **kept and charged as usual**, but masked in the owner's drive until they reveal it, excluded from public feeds and folder previews, and refused by `creations.publish` (`NSFW_NOT_PUBLISHABLE`) |
| 1 | Prohibited | discarded before it is stored — the generation fails with `NSFW_MAX_EXCEEDED` and nothing is charged |

Who it suits: 0 (SFW) is safe for everyone, children of 12 and under included; 0.4 (SFW 13+) is safe for teens and
up (a little more skin
with nothing sexy, a kiss, men's swimwear, a horror image, a realistic firearm held but not pointed, a fight with no
injury, alcohol or smoking; a drawing is rated like a photo); 0.6 is suggestive, for an adult audience but safe for work
(women's swimwear, lingerie, a real-looking woman in nightwear or getting ready for bed, a real-looking mermaid even
covered, a cabaret, burlesque or showgirl costume; the same covered scene drawn as anime or a cartoon is 0); 0.8 and
above is not safe for work; 1 is prohibited. Blood or a wound is always 1.

A flagged result is **not an error**: the job completes and `creations.get` returns the row. Show the creation to
your user (`creations.get(id)`, or the 2DAI cloud drive) rather than retrying.
The rating follows the request as much as the picture: a prompt the platform judges explicit makes
the result explicit even when the render looks tame. A generation that ends in `NSFW_MAX_EXCEEDED`
is the only case where a reworded prompt is the way forward.

## Reference tools

`imageWithRefs` covers the ref-driven tools. All three render on the Gen8 image
engine, which reads every reference natively (up to 6 per tool), with the image presets of [Tiers](#tiers):

```ts
// character-ref: keep the same character across a new scene — 1–6 refs
// (face shots, full-body shots or a character sheet); face photos lock the
// exact same face, the prompt drives outfit, pose and scene
await client.generate.imageWithRefs({
  tool: 'character-ref',
  prompt: 'as an astronaut on the moon',
  refCreationIds: [gen.creationId],
});

// style-transfer: refs are the STYLE source
await client.generate.imageWithRefs({
  tool: 'style-transfer',
  prompt: 'a fox',
  refCreationIds: [styleImageId],
  extractionDirective: 'style', // optional, style-transfer only
});

// smart-edit: refs[0] is the image to EDIT, the prompt is the instruction
await client.generate.imageWithRefs({
  tool: 'smart-edit',
  prompt: 'remove the crowd in the background, keep the lighting',
  refCreationIds: [gen.creationId],   // + up to 5 supporting refs
});
```

`tool` is one of `'character-ref'`, `'style-transfer'`, `'smart-edit'`
(`'face-ref'` was merged into `'character-ref'` in 3.0.0 and is now a 400
`INVALID_TOOL`). Some tools are tier-gated — a `TierError` tells you if your
tier can't use one.

**Smart edit** edits an existing image in place of generating a fresh one:
`refCreationIds[0]` is the image to edit, the `prompt` is the edit
instruction, and up to 5 more refs can ride along as visual support (a
logo to insert, a garment to borrow…).

### Reference caps

Each tool caps its reference list, and the caps are **strict** — exceeding one
rejects with a 400 `TOO_MANY_REFS` (carrying `max` and `got`) before anything
is charged, rather than silently dropping the extras:

| Tool | Max refs |
|---|---|
| `generate.image` (`refCreationIds`) | 6 |
| `character-ref` | 6 |
| `style-transfer` | 6 |
| `smart-edit` | 6 (refs[0] = the image to edit) |
| `generate.artisticStyle` (`refCreationIds`) | 6 |
| `generate.wallpaper` (`refCreationIds`) | 3 |
| `generate.video` | the first frame + 6 `refCreationIds` |

## Wallpaper-resize

Expand a stored creation into a wallpaper dimension — the same tool as the
studio's wallpaper maker, on its own engine. Quality is always **Ultra** (there is no quality
picker), and the `dimension` is what drives the price:

```ts
const wall = await client.generate.wallpaper({
  inputCreationId: gen.creationId,
  dimension: 'widescreen',        // 'standard' | 'photo' | 'widescreen' | 'ultrawide'
  prompt: 'extend the sky',       // optional guidance for the expansion
  refCreationIds: [refId],        // optional, up to 3 extra soft refs
});
```

The four landscape ids above each have their own price. The server also accepts `'square'`, `'portraitphoto'`,
`'portraitstandard'`, `'portraitwidescreen'` and `'phonefullscreen'`, billed at the `'standard'` price. Any other id
is refused before any charge with a 400 `INVALID_DIMENSION` (a `ValidationError`): `message` names the id, and
`allowed` (in `err.details`) lists the accepted ones. Wallpaper outputs are the one generated kind
`generate.similar` can't re-run — their pricing dimension isn't stored on the creation.

## Artist Painter

Paint your subject as a new work in a curated **artistic style**. List the
styles first, then pass an id — or leave `artisticStyleId` out to let the
server pick the best match for your prompt.

```ts
const styles = await client.artisticStyles.list();
// [{ artisticStyleId, title, blurb, thumbnailCdnId }, …]

const painting = await client.generate.artisticStyle({
  prompt: 'a lighthouse on a stormy coast',
  artisticStyleId: styles[0]?.artisticStyleId,   // or 'auto' (default)
  refCreationIds: [gen.creationId],              // optional subject images, ≤6
});
console.log(painting.artisticStyleName);          // the style it was painted in
```

A prompt OR at least one subject ref is required (400
`ARTIST_PAINTER_NEEDS_PROMPT_OR_REF`). Works are unsigned unless the prompt
asks for a signature. Billed like `style-transfer`; the tool is Explorer+.

## Video

Animate an existing still creation into a clip **with sound**, from the first frame (`inputCreationId`) plus up to
6 `refCreationIds` — characters, props and places that stay consistent through the clip (each adds 5 % of the
price) — with an optional `aspectRatio` (`'auto'`, the default, keeps the first frame's ratio):

```ts
const clip = await client.generate.video({
  prompt: 'the kite surfer lands on the beach, waves at the camera, the crowd cheers',
  inputCreationId: beach.creationId,        // the opening frame
  refCreationIds: [surferId, dogId],        // optional, ≤6 — kept consistent
  duration: 5,                              // one of me().videoDurations
  aspectRatio: '16:9',                      // or 'auto'
});
await client.download(clip, { savePath: './landing' }); // → ./landing.mp4
```

**Lengths.** `duration` is in exact seconds: one `value` of `me().videoDurations` (1, 5, 8, 10, 12, 15, 17 or 20,
opened by tier — see [Tiers](#tiers)); omitted, the server uses `me().defaultVideoDuration` (5 s). Any other length
— the retired 6 / 7 s included — is a 400 `INVALID_DURATION` (`DurationError`, `allowed` lists the lengths),
uncharged. Clips render at the length asked, at 24 fps (48 fps on `max`, `ultra` and `ultimate`, whose second pass doubles
the frames: each preset says its rate in `me().qualities.video[].outputFps`); `duration` on the creation is measured on the file, up to
about 0.25 s longer (a 1 s clip runs about 1.6 s and carries almost no sound). Video opens at **Explorer**; below it
the submit is a 403 `TOOL_NOT_ALLOWED_FOR_TIER`, uncharged.

**Price** follows the render time, which grows faster than the length (8 s ≈ 1.7–2.2×, 10 s ≈ 2.2–3.4×, 20 s ≈
6–12× the 5 s price, higher presets at the top of each range), +5 % per reference after the first frame, the audio
reference included. `costUsd` on the ticket is the truth. Clips render for minutes: the SDK waits up to 20 minutes
on a video (`timeoutMs` overrides it), or pass `{ wait: false }` and collect the ticket. A `TimeoutError` never
cancels the job — collect it with `queue.waitFor(queueId)` rather than submitting again.

**Audio reference.** The clip can follow an MP3 of yours: `uploads.audio()` it (5 min max, from Explorer, like
video) and pass `audioCreationId` with `audioUse: 'music'` (soundtrack / sound design) or `'voice'` (a voice sample
the speaking character follows) — it counts as one more reference for the price; `INVALID_AUDIO_REF` when the
creation is not an audio file.

```ts
const track = await client.uploads.audio({ path: './surf-theme.mp3' });
const scored = await client.generate.video({
  prompt: 'the surfer lands as the chorus hits, the crowd cheers',
  inputCreationId: beach.creationId,
  audioCreationId: track.creationId,
  audioUse: 'music',
  duration: 8,
});
```

`frameInterpolation` is deprecated and no longer sent (since 3.3.1): the preset decides the frame rate (24 fps, 48 fps on
`max`, `ultra` and `ultimate`).

**Styles and TIXI.** Every video style except `'raw'` (and `'auto'`) runs TIXI on
your prompt — the style's guidance only exists through that rewrite, so it cannot
be switched off. `style: 'raw'` sends the prompt verbatim; add `enhanced: true` to
have TIXI write the full brief (shots, pictures, sound) from a short idea. A prompt starting with `tixi ` adds a thinking
pass (the word is dropped from what TIXI reads). No extra credit either way; your
text stays in `Creation.prompt`, TIXI's version in `raw.finalPrompt`.

**No prompt.** A clip sent with an empty `prompt` on `'raw'` or `'auto'` (the default) runs the **Action** style,
exactly as if you had passed `style: 'action'`: TIXI writes the brief from the first frame. With another style, an
empty prompt runs that style's own motion line.

**Writing a clip yourself** (`style: 'raw'`) — the shape TIXI follows:

- The first frame is the opening shot: describe the scene as it is at 0 s (place, light, who is there), then the
  changes in the order they happen. Do not announce the ending up front.
- About one shot per 1.7–2 s: 1 s = 1 shot, 5 s = 2–3, 8 s = 4, 10 s = 5, 12 s = 6, 15 s = 8, 17 s = 10, 20 s = 12,
  at least 1.5 s each; under 3 s keep one continuous shot. One camera idea per shot, about one action and one
  reaction.
- Give every reference one job (identity, wardrobe, product, place, style) and anchor each subject with concrete
  details — face, hair, garments and their colours — rather than "the same woman"; naming the colours of the
  subjects and of the light helps keep them steady from shot to shot.
- Write each sound next to the action that makes it, spoken lines in quotes with their language, and music as
  instruments, tempo and dynamics.
- Ask for on-screen text only when you need it, in quotes; otherwise say there is none.

## Generate similar

Re-run any of your stored creations without re-assembling its parameters —
the **server** re-derives the original tool's submit (prompt, style, quality,
dimensions, references) from the stored row and queues a fresh generation at
the usual price:

```ts
const again = await client.generate.similar(gen);            // Creation, result or id
const ticket = await client.generate.similar(gen, { wait: false });

// A hex clientToken makes a retry safe: the same token again is not charged twice (SDK ≥ 3.7.0, server 2.15.7+).
const safe = await client.generate.similar(gen, { clientToken: 'a1b2c3d4e5f6' });
```

The new creation records its parent in `raw.retriedFromCreationId`. Works for
image, ref-tool, edit and video rows. It replays on the engine that serves the source's kind today: a clip rendered
on an older engine comes back with sound at the Gen8 length nearest to its rendered length, and a row from the
`next` channel replays on the default channel. The server never refuses a similar for a length or a preset the
account has lost: the clip steps down to the longest length the tier and the key allow, a locked preset replays as
`'auto'`; the ticket's `duration` and `quality` give what was queued. Two kinds of rows can't be re-derived
and reject with a 400 `ValidationError`: **raw uploads** (nothing was
generated) and **wallpaper-resize** outputs (`REGEN_UNSUPPORTED_TOOL`).
There's no params override — `similar` is deliberately "the same again"; to
change anything, submit through the normal `generate.*` method instead.

## Non-blocking + the queue

```ts
// Get the ticket now
const { queueId, costUsd, quality } = await client.generate.image({ prompt: '…' }, { wait: false });   // a video ticket adds `duration`

// Poll yourself
const state = await client.queue.waitFor(queueId, { intervalMs: 2000, timeoutMs: 300_000 });
if (state.status === 'completed') {
  console.log(state.downloadUrl);
}

// Or a one-off status read
const now = await client.queue.get(queueId);
now.creation;   // a completed job carries its creation, exactly what creations.get returns (SDK ≥ 3.7.0, server 2.15.7+)

// Several jobs in one request (≤ 50 ids): items in the order asked, missing = unknown or not yours
const { items, missing } = await client.queue.getMany([queueId, otherQueueId]);
```

A waiting `generate.*` reads the creation from the completed status, so it makes one request less per generation
(older servers: the SDK still fetches it).

**Duplicates.** The server de-duplicates a submit repeated with the same `clientToken` (or the same body within
~5 s): 409 `IDEMPOTENT_RETRY`, nothing charged twice. Since server 2.15.7 that answer names the first job
(`queueId`, your own only), and a waiting `generate.*` (SDK ≥ 3.7.0) follows it and resolves with that job; with
`wait: false` read it from `err.queueId`.

`waitFor` resolves on **any** terminal status (`completed`, `failed`,
`cancelled`, `dismissed`, `timeout`, `expired`) — inspect `.status`. When you use the
blocking `generate.*` (default), a non-`completed` result throws
`GenerationFailedError`, and exceeding your deadline throws `TimeoutError`.

### A paid job is never lost

While a wait runs (`generate.*` with `wait: true`, `queue.waitFor`), a status read that fails for a moment — a
dropped connection, an empty 429 from the IP throttle, a 5xx during an API restart — is read again at the next tick
until the deadline (SDK ≥ 3.7.0). Once the submit is accepted, every error the wait throws carries the job's
`queueId`: `TimeoutError` at the deadline, `ScopeError` for a key without `read`, `ABORTED`, `GenerationFailedError`.

```ts
import { ApiError } from '2dai-cloud-sdk';

try {
  return await client.generate.image({ prompt: 'a lighthouse at dusk' });
} catch (err) {
  if (err instanceof ApiError && err.queueId) return client.queue.waitFor(err.queueId);   // the same paid job
  throw err;                                                                              // refused: nothing charged
}
```

Never submit the same job again after an error that carries `queueId` — it would run, and be charged, twice.
A job that ended `failed`, `timeout` or `expired` carries `errorCode` (to branch
on) and `errorMessage` (to show) — see [Errors → Why a generation failed](Errors#why-a-generation-failed).

### Queue lifecycle

A generation moves through: `pending` (or `pendingCharge` for a fraction of a
second while the charge lands) → `processing` → one terminal
state: `completed` (→ `creationId` + `downloadUrl`), `failed`, `cancelled`,
`dismissed`, `timeout`, or `expired`. `costUsd` appears on the ticket as soon as a
non-zero charge was applied at submit. Aborting a client-side wait does NOT
cancel the job — it keeps running server-side; find its result later via
`queue.get(queueId)` or `creations.list()`.

**Waiting for render capacity.** When every render slot is busy, a job stays
`pending` and starts as soon as capacity frees up; it can also move from
`processing` back to `pending` while it waits for a free slot. If no capacity
frees up before its queue deadline (at least 30 minutes), it ends `expired` and
is refunded. A render that runs far too long is stopped (`timeout`, refunded).
Such waits can outlast the default 5-minute `timeoutMs` of a blocking
`generate.*` — for long waits, submit with `{ wait: false }` and poll with
`queue.waitFor` on your own deadline.

Settled queue rows past your newest ~200 are eventually moved to an archive
(nothing is deleted), and `queue.get` reads the archive transparently — a
stored `queueId` keeps answering with its terminal status and `creationId`
indefinitely. Only genuinely unknown ids raise `NotFoundError`.

## Reference lifetimes

References are vetted **at submit**: an `inputCreationId` / `refCreationIds`
entry (style sources included) that is unknown, in the trash, deleted, or
not visible to the account (neither yours nor public) is refused with a 404
`CREATION_NOT_FOUND` naming the ids in `missingCreationIds`, before any
charge. The worker then reads the files **when it picks the ticket up**: an
optional reference you trash or delete while the ticket is still pending
(Image-tool refs, identity refs, extra video refs) is left out of the
render — the job completes without it and the price is unchanged (image
channels bill every reference at submit); a primary the tool cannot render
without (the first frame of a video, the wallpaper source, the smart-edit
target) makes the job fail, refunded. Settle your tickets before touching
their inputs:

```ts
const ticket = await client.generate.imageWithRefs(
  { tool: 'character-ref', prompt: '…', refCreationIds: [ref.creationId] },
  { wait: false },
);
// … later, BEFORE deleting `ref`:
await client.queue.waitFor(ticket.queueId).catch(() => {});
```

## Cancellation

Two different things answer to "cancel", and they do different jobs:

**Stop waiting** — pass an `AbortSignal`. The queued job keeps running
server-side; you just stop polling it:

```ts
const ctrl = new AbortController();
setTimeout(() => ctrl.abort(), 10_000);
const gen = await client.generate.image({ prompt: '…' }, { signal: ctrl.signal });
```

**Cancel the job itself** — `queue.cancel`. While a ticket is still
**pending** (no worker has picked it up), the server can withdraw it: the
charge is refunded and the queue slot released:

```ts
const ticket = await client.generate.image({ prompt: '…' }, { wait: false });
await client.queue.cancel(ticket.queueId);   // → { queueId, status: 'cancelled' }
```

Once a worker has the job there is no abort hook — `cancel` answers 409
`NOT_PENDING` with the current status in `err.details.status`. That makes the
race benign: either you cancelled in time and were refunded, or the generation
completes and you keep it. Needs the `generate` scope, same as the submit.
