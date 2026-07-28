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
| `quality` | quality id, or `'auto'` (default) |
| `aspectRatio` | `'1:1'`, `'16:9'`, `'9:16'`, `'4:3'`, `'3:4'`, `'3:2'`, `'2:3'` |
| `width` / `height` | explicit dims (override `aspectRatio`) |
| `negativePrompt` | things to avoid |
| `enhanced` | prompt enhancement |
| `allowNSFW` | opt in where your account permits |
| `refCreationIds` | up to 3 soft-conditioning references |

### Aspect ratios

The `aspectRatio` sugar maps to sensible ~1MP dimensions (all multiples of 16).
Pass explicit `width`/`height` if you need exact control.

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
```

`tool` is one of `'face-ref'`, `'character-ref'`, `'style-transfer'`. Some tools
are tier-gated — a `TierError` tells you if your tier can't use one.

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
`cancelled`, `dismissed`, `timeout`) — inspect `.status`. When you use the
blocking `generate.*` (default), a non-`completed` result throws
`GenerationFailedError`, and exceeding your deadline throws `TimeoutError`.

### Queue lifecycle

A generation moves through: `pending` (or `pendingCharge` for a fraction of a
second while the charge lands) → `processing`/`inProgress` → one terminal
state: `completed` (→ `creationId` + `downloadUrl`), `failed`, `cancelled`,
`dismissed`, or `timeout`. `costUsd` appears on the ticket as soon as a
non-zero charge was applied at submit. Aborting a client-side wait does NOT
cancel the job — it keeps running server-side; find its result later via
`queue.get(queueId)` or `creations.list()`.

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

Pass an `AbortSignal` to stop waiting (the queued job keeps running server-side):

```ts
const ctrl = new AbortController();
setTimeout(() => ctrl.abort(), 10_000);
const gen = await client.generate.image({ prompt: '…' }, { signal: ctrl.signal });
```
