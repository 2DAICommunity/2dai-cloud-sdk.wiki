# Recipes

End-to-end patterns that combine several calls.

## Generate a batch, organised into a folder

```ts
const folder = await client.folders.create({ title: 'Mascots' });

const prompts = ['a red fox mascot', 'a blue owl mascot', 'a green frog mascot'];
const results = await Promise.all(
  prompts.map((prompt) => client.generate.image({ prompt, aspectRatio: '1:1' })),
);

for (const gen of results) {
  await client.creations.move(gen, folder.folderId);
  await client.download(gen, { savePath: `./mascots/${gen.creationId}` });
}
```

## An agent tool: prompt → image on the user's account

```ts
async function makeImage(prompt: string): Promise<{ url: string; costUsd?: number }> {
  const gen = await client.generate.image({ prompt });
  return { url: gen.downloadUrl!, costUsd: gen.costUsd };
}
```

## Check headroom before spending

```ts
const me = await client.me();
const remaining = me.key.spendLimitUsd == null
  ? me.creditUsd
  : Math.min(me.creditUsd, me.key.spendLimitUsd - me.key.spentUsd);

if (remaining < 0.1) throw new Error('Low balance');
await client.generate.image({ prompt: '…' });
```

## Non-blocking fan-out, then collect

```ts
const tickets = await Promise.all(
  prompts.map((p) => client.generate.image({ prompt: p }, { wait: false })),
);

const finished = await Promise.all(
  tickets.map((t) => client.queue.waitFor(t.queueId, { timeoutMs: 300_000 })),
);

const done = finished.filter((s) => s.status === 'completed');
```

## Upload a reference, then a face-consistent series

```ts
const ref = await client.uploads.image({ path: './hero.jpg' });

const scenes = ['on a beach', 'in a snowy forest', 'on a city rooftop'];
for (const scene of scenes) {
  const gen = await client.generate.imageWithRefs({
    tool: 'face-ref',
    prompt: scene,
    refCreationIds: [ref.creationId],
  });
  await client.download(gen, { savePath: `./series/${scene.replace(/\W+/g, '_')}` });
}
```

## Publish your best, mirror to a local gallery

```ts
const page = await client.creations.list({ limit: 100 });
for (const c of page.creations) {
  if (!c.isUploaded) await client.creations.publish(c);        // publish generated work
  await client.cdn.download(c, { savePath: `./gallery/${c.creationId}` });
}
```

## Empty the trash

```ts
let page = await client.creations.list({ trashed: true, limit: 100 });
for (const c of page.creations) {
  await client.creations.delete(c); // already trashed → permanent delete
}
```

## Page through a large drive

`list` pages by date cursor — pass the previous page's `nextBeforeDate`:

```ts
let cursor: string | undefined;
do {
  const page = await client.creations.list({ limit: 50, beforeDate: cursor });
  handle(page.creations);
  cursor = page.nextBeforeDate;
} while (cursor);
```

## A self-cleaning integration test

Pattern for CI suites that generate on a real account and leave nothing
behind — settle fire-and-forget tickets **before** purging, then purge in
reverse dependency order:

```ts
const made: string[] = [];   // creationIds this run produced
const tickets: string[] = []; // queueIds still in flight

afterAll(async () => {
  for (const q of tickets) {
    try {
      const st = await client.queue.waitFor(q, { timeoutMs: 120_000 });
      if (st.creationId) made.push(st.creationId);
    } catch { /* failed → refunded, nothing landed */ }
  }
  for (const id of made.reverse()) {
    try { await client.creations.trash(id); await client.creations.delete(id); }
    catch { /* best-effort */ }
  }
});
```

## Cancel a slow generation

```ts
const ctrl = new AbortController();
const t = setTimeout(() => ctrl.abort(), 20_000);
try {
  const gen = await client.generate.image({ prompt: '…', quality: 'max' }, { signal: ctrl.signal });
} catch (err) {
  // TimeoutError / aborted — the job may still finish server-side; find it via creations.list
} finally {
  clearTimeout(t);
}
```
