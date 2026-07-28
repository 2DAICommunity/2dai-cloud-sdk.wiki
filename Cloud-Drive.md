# Cloud Drive

Organise your library from code: folders (collections), moving creations,
trash/restore, permanent delete, and publishing to the public feed.

- Reading (list folders/creations) needs the `read` scope.
- Organising (folders, move, trash, restore, delete) needs `manage`.
- Publishing / unpublishing needs `publish`.

## Folders (collections)

```ts
// List
const folders = await client.folders.list();

// Create
const folder = await client.folders.create({ title: 'Brand assets', description: 'logos + refs' });

// Rename / re-describe
await client.folders.update(folder.folderId, { title: 'Brand kit' });

// Delete — contained creations detach to the drive root…
await client.folders.delete(folder.folderId);
// …or send them to trash instead:
await client.folders.delete(folder.folderId, { trashContents: true });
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
```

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
