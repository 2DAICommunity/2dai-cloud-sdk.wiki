# Generating

All generation goes through an async queue. By default the SDK **polls to
completion** and resolves the finished creation; pass `{ wait: false }` to get
the queue ticket immediately.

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
| `style` | style id, or `'auto'` (default) |
| `quality` | quality id, or `'auto'` (default). Recommended: `'max'` (best balance of detail and price); `'ultimate'` for the highest resolution. `ultra` / `ultimate` are tier-gated — `client.me()` lists the presets your account may submit |
| `aspectRatio` | `'1:1'`, `'16:9'`, `'9:16'`, `'4:3'`, `'3:4'`, `'3:2'`, `'2:3'` |
| `width` / `height` | explicit dims (override `aspectRatio`) |
| `negativePrompt` | things to avoid |
| `enhanced` | rewrite the prompt with TIXI first — see [Prompt enhancement](#prompt-enhancement-tixi) |
| `allowNSFW` | opt in where your account permits |
| `refCreationIds` | up to 3 soft-conditioning references |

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

Worth knowing: `enhanced` is not a global switch. **face-ref**, **character-ref**
and **wallpaper-resize** always run TIXI — their directives are built around it,
so the flag is redundant there. On **`generate.video`** it only matters with
`style: 'raw'`: every other video style (and `'auto'`) runs TIXI anyway, because
the style's guidance only exists through that rewrite (see [Video](#video)).

### Aspect ratios

The `aspectRatio` sugar maps to sensible ~1MP dimensions (all multiples of 16).
Pass explicit `width`/`height` if you need exact control.

## Content rating

Every output is rated by the platform's classifier and the creation carries the result:
`nsfwRate` (one of 0, 0.6, 0.8, 0.99, 1) and `nsfwFlagged` (true from 0.8 up).

| `nsfwRate` | Tier | What it means for the creation |
|---|---|---|
| 0 / 0.6 | SFW / Suggestive | nothing changes |
| 0.8 / 0.99 | Near-nude / Adult | **kept and charged as usual**, but masked in the owner's drive until they reveal it, excluded from public feeds and folder previews, and refused by `creations.publish` (`NSFW_NOT_PUBLISHABLE`) |
| 1 | Prohibited | discarded before it is stored — the generation fails with `NSFW_MAX_EXCEEDED` and nothing is charged |

A flagged result is **not an error**: the job completes, `creations.get` returns the row, and
`viewUrl` opens it in the owner's drive for review. Show that to your user instead of retrying.
The rating follows the request as much as the picture: a prompt the platform judges explicit makes
the result explicit even when the render looks tame. A generation that ends in `NSFW_MAX_EXCEEDED`
is the only case where a reworded prompt is the way forward.

## Reference tools

`imageWithRefs` covers the ref-driven tools:

```ts
// Keep a face across a new scene
await client.generate.imageWithRefs({
  tool: 'face-ref',
  prompt: 'as an astronaut on the moon',
  refCreationIds: [gen.creationId],
});

// character-ref: keep a subject/character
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
  refCreationIds: [gen.creationId],   // + up to 3 supporting refs
});
```

`tool` is one of `'face-ref'`, `'character-ref'`, `'style-transfer'`,
`'smart-edit'`. Some tools are tier-gated — a `TierError` tells you if your
tier can't use one.

**Smart edit** edits an existing image in place of generating a fresh one:
`refCreationIds[0]` is the image to edit, the `prompt` is the edit
instruction, and up to 3 more refs can ride along as visual support (a
logo to insert, a garment to borrow…).

### Reference caps

Each tool caps its reference list, and the caps are **strict** — exceeding one
rejects with a 400 `TOO_MANY_REFS` (carrying `max` and `got`) before anything
is charged, rather than silently dropping the extras:

| Tool | Max refs |
|---|---|
| `generate.image` (`refCreationIds`) | 3 |
| `face-ref` / `character-ref` | 6 |
| `style-transfer` | 3 |
| `smart-edit` | 4 (refs[0] = the image to edit) |
| `generate.wallpaper` (`refCreationIds`) | 3 |

## Wallpaper-resize

Expand a stored creation into a wallpaper dimension — the same tool as the
studio's wallpaper maker. Quality is always **Ultra** (there is no quality
picker), and the `dimension` is what drives the price:

```ts
const wall = await client.generate.wallpaper({
  inputCreationId: gen.creationId,
  dimension: 'widescreen',        // 'standard' | 'photo' | 'widescreen' | 'ultrawide'
  prompt: 'extend the sky',       // optional guidance for the expansion
  refCreationIds: [refId],        // optional, up to 3 extra soft refs
});
```

An unknown `dimension` is rejected (fail-closed) rather than priced at a
default. Wallpaper outputs are the one generated kind `generate.similar`
can't re-run — their pricing dimension isn't stored on the creation.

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
  refCreationIds: [gen.creationId],              // optional subject images, ≤3
});
console.log(painting.artisticStyleName);          // the style it was painted in
```

A prompt OR at least one subject ref is required (400
`ARTIST_PAINTER_NEEDS_PROMPT_OR_REF`). Works are unsigned unless the prompt
asks for a signature. Billed like `style-transfer`; the tool is Explorer+.

## Video

Animate an existing still creation:

```ts
const vid = await client.generate.video({
  prompt: 'slow camera push-in, gentle parallax',
  inputCreationId: gen.creationId,
  duration: 5,        // seconds; longer durations are tier-gated
});
await client.download(vid, { savePath: './clip' }); // → ./clip.mp4
```

Video lengths are 5, 6 or 7 s (7 needs Supporter+); 5 s is the recommended
shot. `frameInterpolation: true` doubles the frame rate for twice the price.

**Styles and TIXI.** Every video style except `'raw'` (and `'auto'`) runs TIXI on
your prompt — the style's guidance only exists through that rewrite, so it cannot
be switched off. `style: 'raw'` sends the prompt verbatim; add `enhanced: true` to
have TIXI write the motion scenario (Video) or the full Gen8 Flash brief (shots,
pictures, sound) from a short idea. A prompt starting with `tixi ` adds a thinking
pass (the word is dropped from what TIXI reads). No extra credit either way; your
text stays in `Creation.prompt`, TIXI's version in `raw.finalPrompt`.

### Gen8 Flash (Preview)

`videoModel: 'next'` runs **Gen8 Flash**, the preview of 2DAI's next video
engine. Clips come out **with sound**, from a first frame (`inputCreationId`)
plus up to 6 `refCreationIds` — characters, props and places that stay
consistent through the clip (each adds a surcharge) — with an optional
`aspectRatio` (`'auto'` keeps the first frame's ratio; `frameInterpolation`
does not apply). Lengths and presets follow the account: `fast` quality and
1, 5, 8 or 10 s at launch, more with the next releases and higher tiers —
read `me().videoDurationsNext` and `me().qualities.videoNext` instead of
guessing; a length or preset the account may not submit is refused with a
403 (`INSUFFICIENT_TIER` / `QUALITY_NOT_ALLOWED_FOR_TIER`) before any charge.
A 1 s clip carries almost no sound. Long clips render for several minutes:
the SDK waits up to 20 minutes on a `next` clip (`timeoutMs` overrides it),
or pass `{ wait: false }` and collect the ticket. The clip can follow an
**audio reference** of yours: `uploads.audio()` an MP3 (5 min max, Holder+) and
pass `audioCreationId` with `audioUse: 'music'` (soundtrack / sound design) or
`'voice'` (a voice sample the speaking character follows) — it counts as one
more reference for the price; 400 `AUDIO_REF_NEXT_ONLY` on the default model,
`INVALID_AUDIO_REF` when the creation is not an audio file. With `style:
'raw'` you bring the scenario yourself — the opening frame, the shots in
order, and the sound you expect; add `enhanced: true` (or any other style) and
TIXI writes the full brief around your idea and the audio.

```ts
const clip = await client.generate.video({
  videoModel: 'next',
  prompt: 'the kite surfer lands on the beach, waves at the camera, the crowd cheers',
  inputCreationId: beach.creationId,        // the opening frame
  refCreationIds: [surferId, dogId],        // optional, ≤6 — kept consistent
  duration: 10,                             // one of me().videoDurationsNext
  aspectRatio: '16:9',                      // or 'auto'
});
await client.download(clip, { savePath: './landing' }); // → ./landing.mp4

// With an audio reference: your MP3 as the soundtrack, or 'voice' for a voice sample
const track = await client.uploads.audio({ path: './surf-theme.mp3' });
const scored = await client.generate.video({
  videoModel: 'next',
  prompt: 'the surfer lands as the chorus hits, the crowd cheers',
  inputCreationId: beach.creationId,
  audioCreationId: track.creationId,
  audioUse: 'music',
  duration: 8,
});
```

## Generate similar

Re-run any of your stored creations without re-assembling its parameters —
the **server** re-derives the original tool's submit (prompt, style, quality,
dimensions, references) from the stored row and queues a fresh generation at
the usual price:

```ts
const again = await client.generate.similar(gen);            // Creation, result or id
const ticket = await client.generate.similar(gen, { wait: false });
```

The new creation records its parent in `raw.retriedFromCreationId`. Works for
image, ref-tool, edit and video rows. Two kinds of rows can't be re-derived
and reject with a 400 `ValidationError`: **raw uploads** (nothing was
generated) and **wallpaper-resize** outputs (`REGEN_UNSUPPORTED_TOOL`).
There's no params override — `similar` is deliberately "the same again"; to
change anything, submit through the normal `generate.*` method instead.

## Non-blocking + the queue

```ts
// Get the ticket now
const { queueId, costUsd } = await client.generate.image({ prompt: '…' }, { wait: false });

// Poll yourself
const state = await client.queue.waitFor(queueId, { intervalMs: 2000, timeoutMs: 300_000 });
if (state.status === 'completed') {
  console.log(state.downloadUrl);
}

// Or a one-off status read
const now = await client.queue.get(queueId);
```

`waitFor` resolves on **any** terminal status (`completed`, `failed`,
`cancelled`, `dismissed`, `timeout`, `expired`) — inspect `.status`. When you use the
blocking `generate.*` (default), a non-`completed` result throws
`GenerationFailedError`, and exceeding your deadline throws `TimeoutError`.
A job that ended `failed`, `timeout` or `expired` carries `errorCode` (to branch
on) and `errorMessage` (to show) — see [Errors → Why a generation failed](Errors#why-a-generation-failed).

### Queue lifecycle

A generation moves through: `pending` (or `pendingCharge` for a fraction of a
second while the charge lands) → `processing`/`inProgress` → one terminal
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

A queued ticket reads its `refCreationIds` from the CDN **when the worker
picks it up**, not at submit time. If you trash + permanently delete a
reference while a ticket that uses it is still pending, the job fails with a
CDN fetch error. You are auto-refunded, but the generation is lost — settle
your tickets before destroying their inputs:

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
