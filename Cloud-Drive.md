# Cloud Drive

Organise your library from code: folders (collections), moving creations,
trash/restore, permanent delete, and publishing to the public feed.

- Reading (list folders/creations) needs the `read` scope.
- Organising (folders, move, trash, restore, delete) needs `manage`.
- Publishing / unpublishing needs `publish`.

## Folders (collections)

```ts
// List — newest first, one page at a time (limit default 20, max 100)
let page = await client.folders.list({ limit: 50 });
const all = [...page.folders];
while (page.nextBeforeDate) {
  page = await client.folders.list({ limit: 50, beforeDate: page.nextBeforeDate });
  all.push(...page.folders);
}

// Create
const folder = await client.folders.create({ title: 'Brand assets', description: 'logos + refs' });

// Rename / re-describe
await client.folders.update(folder.folderId, { title: 'Brand kit' });

// Delete — contained creations detach to the drive root…
await client.folders.delete(folder.folderId);
// …or send them to trash instead:
await client.folders.delete(folder.folderId, { trashContents: true });
```

`list()` hands back a page — `{ folders, nextBeforeDate }` — not a bare array, so
an account with hundreds of collections never pays for all of them at once. The
cursor works exactly like the creation list's: `nextBeforeDate` comes back only
while a further page may exist. Calling `list(signal)` with a bare `AbortSignal`
still works.

`list` also takes a `sort` — `index` (the sidebar's drag-reorder order),
`date-desc`, `date-asc`, `name-asc`, `name-desc`, `update-desc` — the same
vocabulary the studio uses. Only the default and `date-desc` orderings emit
`nextBeforeDate` (the cursor filters on the creation date, so it can't page any
other order without skipping rows); for the rest, raise `limit` — at 100 it
covers any realistic drive.

```ts
const byName = await client.folders.list({ sort: 'name-asc', limit: 100 });
```

## Moving creations

```ts
// Into a folder
await client.creations.move(gen, folder.folderId);

// Back to the drive root
await client.creations.move(gen, 'root');   // or: move(gen, null)
```

Every method accepts a creation id **or** any object that carries one
(a `Creation`, a generation result, a `QueueState`).

## Browsing the drive

```ts
// A folder's contents
const inFolder = await client.creations.list({ folderId: folder.folderId });

// Ungrouped root
const root = await client.creations.list({ folderId: 'root' });

// The trash
const trash = await client.creations.list({ trashed: true });

// Paginate (newest first)
let page = await client.creations.list({ limit: 50 });
while (page.nextBeforeDate) {
  page = await client.creations.list({ limit: 50, beforeDate: page.nextBeforeDate });
}

// Everything BUILT FROM a given creation — any reference slot (image refs,
// face/character refs, style sources) or lineage parent (retry, crop, erase,
// clone, edit) counts, and clone families are expanded server-side, exactly
// like the studio's filter-by-reference lens.
const derived = await client.creations.list({ usedRef: gen });
```

## Cloning

`clone` makes a byte-identical duplicate (images only) with its **own** CDN
file — trashing either copy never breaks the other. The copy inherits the
original's description, tags and moderation verdict (same bytes, nothing is
re-scored), lands private in the **same folder** as the original (`move` it
afterwards to relocate), and costs no credit. It rides the same tier +
storage-quota gates as an upload, and needs the `manage` scope:

```ts
const copy = await client.creations.clone(gen);
copy.isCloned;               // true
copy.clonedFromCreationId;   // gen's id — chains are flattened: cloning a
                             // clone still points at the ORIGINAL
```

Typical use: keep one master library and fan copies out into per-project
folders, without re-uploading bytes or re-running moderation. Video rows
reject with `CLONE_UNSUPPORTED_MEDIA`.

## Trash, restore, delete

```ts
await client.creations.trash(gen);      // reversible
await client.creations.restore(gen);    // undo

// Permanent delete — must be trashed first (else 409 NOT_IN_TRASH)
await client.creations.trash(gen);
await client.creations.delete(gen);     // purges the CDN copy too
```

## Where API creations land (`source`)

Creations made through the SDK / raw REST / MCP are stamped with a `source`
(`'sdk'`, `'api'`, `'mcp'`; studio creations are `'web'`) and surface in the
dashboard's **Cloud Drive → Activities → SDK / MCP** collections, on top of
the usual All / History / Uploads views. The field is on every `Creation`
row (SDK ≥ 2.0.1):

```ts
const page = await client.creations.list({ limit: 50 });
const mine = page.creations.filter(c => c.source === 'sdk');
```

## Publish / unpublish

```ts
await client.creations.publish(gen);    // → { isPublicShared: true }
await client.creations.unpublish(gen);  // → { isPublicShared: false }
```

Only your own **generated** creations can be published; uploaded source files
cannot. Publishing a trashed creation returns `409 CREATION_IN_TRASH` — restore
it first.
