# TIXI chats

`client.chats` lists, searches, reads and organises your conversations with TIXI, the 2DAI assistant (SDK ≥ 3.6.0).

- **Scope:** the opt-in **`chats`** scope, never in a key's defaults, with a verb: `chats` + `read` to list and
  read, `chats` + `manage` to rename, file, trash, restore and delete. Scopes are fixed when a key is minted.
- **Personal keys only:** bot, community and partner keys (keys with a policy) get `KeyPolicyForbiddenError` (403
  `KEY_POLICY_FORBIDDEN`).
- **Read and organise only:** nothing writes a message, creates or branches a chat, edits a message, or changes
  `mode`, `nsfw`, `autoLaunch`, `thinking` or `pinned` (400 `UNSUPPORTED_FIELD`, nothing written). `thinking` is
  Extra Thinking, set on the web: TIXI reasons before each answer in that chat, the same reasoning as a prompt that
  starts with « tixi » in the tools. A read writes nothing: the chat stays « unseen » on the web, no note is posted,
  nothing is settled.
- When TIXI is switched off on the server, every route answers 503 `ASSISTANT_DISABLED`.

## List

```ts
const page = await client.chats.list({
  search: 'fox',            // title + summary, case-insensitive (not the message texts)
  chatFolderId: 'none',     // a chat folder id, or 'none' = chats in no folder
  favorite: true,
  mode: 'image',            // 'free' | 'image' | 'video'
  excludeNsfw: true,        // NSFW chats are listed by default, with nsfw: true
  trashed: false,           // true = the conversations trash
  sort: 'last-message',     // 'updated' | 'created' | 'az' | 'trashed-at'
  limit: 20, page: 1,       // limit 1..100
});
page.chats;    // Chat[]
page.total;    // the filtered set
page.counts;   // { active, trashed, max } for the whole account (max 0 = unlimited)
```

A `Chat` has `chatId`, `title`, `summary`, `mode`, `favorite`, `nsfw`, `chatFolderId` (`null` = none),
`messageCount`, `bytes`, dates, `trashed` / `trashedAt`, `generating` (generations from its cards still queued),
`busy` (TIXI is writing a reply), `branchedFrom` and `lastResult`.

## Read

```ts
const t = await client.chats.get(chatId, { limit: 30, maxChars: 1000 });
t.chat.references;   // the chat's references (index, creationId, kind, role, description, missing)
t.chat.draft;        // the working draft, or null
t.messages;          // a page, oldest first

if (t.hasMore && t.nextBefore !== null) await client.chats.get(chatId, { before: t.nextBefore });  // older
await client.chats.get(chatId, { from: 0 });                                                      // from the start
await client.chats.get(chatId, { from: 12, limit: 1, maxChars: 0 });                              // one message, full
```

- Default: the latest `limit` messages (30). `before` = the page just older than an index; `from` = the page from an
  index on. Not both (400 `INVALID_CURSOR`).
- `maxChars`: `0` or absent (default) = full texts; any other value is clamped to 100..20000. It cuts `text`,
  `reply`, card prompts, variants, reference captions and the draft, and sets `truncated: true` on a cut message.
- 503 `DB_UNAVAILABLE`: the results of the cards could not be read right now (never a page that calls them missing);
  `get` retries it by itself, then throws — retry later.
- A message: `index`, `role`, `createdAt`, `text` (user) or `reply` (TIXI, may hold `<Ref N>` markers), `references`,
  `card`, `system` (a card's generation finished or failed), `blocked` (moderation refused the reply).
- A `card` (TIXI's action): `kind` (`draft`, `generate`, `search`, …), `tool`, `prompt`, `settings`, `costUsd`,
  `status` (`running` › `generated` › `failed` › `draft`), `queueIds` (still queued: `client.queue.get`), and
  `results` — the live creations it made (≤ 24), each with `creationId`, `mediaKind`, `nsfwFlagged` and an absolute
  `downloadUrl` (the SDK resolves the server's `/cdn/file/<cdnId>` on `baseUrl`).
- A trashed chat can be read. Another account's chat, or a deleted one, is `NotFoundError` (`CHAT_NOT_FOUND`).

## Organise

```ts
await client.chats.update(chatId, { title: 'Neon fox', favorite: true });   // title cut at 80
const { chat, previousChatFolderId } = await client.chats.move(chatId, folderId);   // null / 'none' = out
await client.chats.trash(chatId);      // idempotent; 409 TURN_IN_PROGRESS while TIXI is replying
await client.chats.restore(chatId);    // back into its folder if it still exists
await client.chats.delete(chatId);     // for good; 409 NOT_IN_TRASH unless trashed first

await client.chats.restoreMany([id1, id2]);                    // ≤ 200
await client.chats.purge({ olderThanDays: 30 });               // trashed > 30 days ago (≤ 500 per call)
await client.chats.purge({ chatIds: [id1], olderThanDays: 7 }); // those, if trashed long enough
await client.chats.emptyTrash();
```

`update` with neither field answers 400 `NOTHING_TO_UPDATE`, an empty title 400 `INVALID_TITLE`.
`move` on a trashed chat answers 409 `CHAT_TRASHED` (restore it first); an unknown folder 404 `FOLDER_NOT_FOUND`.
`restoreMany` without a valid id answers 400 `NOTHING_TO_RESTORE`.
`purge` refuses a `chatIds` that is not 1..200 valid ids (400 `INVALID_CHAT_IDS`) and an `olderThanDays` that is not
an integer 1..3650 (400 `INVALID_OLDER_THAN_DAYS`); nothing is deleted then.

## Chat folders

```ts
const { folders, max } = await client.chats.folders.list();      // manual order, max 100
const f = await client.chats.folders.create({ title: 'Clients', color: 'teal' });
await client.chats.folders.update(f.chatFolderId, { title: 'Clients 2026', sortIndex: 0 });
await client.chats.folders.reorder([f.chatFolderId]);            // these first, the others follow
await client.chats.folders.delete(f.chatFolderId, { items: 'keep' });   // or 'trash'
```

Titles 1..40 characters; colours `violet`, `indigo`, `blue`, `sky`, `teal`, `green`, `amber`, `orange`, `pink`,
`red`. `delete` with `items: 'trash'` sends the folder's chats to the trash first (restorable; a chat where TIXI is
replying is skipped). These folders are not Cloud collections (`client.folders`).

## REST

| Method + path | Scope | Notes |
|---|---|---|
| `GET /v1/chats` | `chats` + `read` | `search`, `chatFolderId`, `favorite`, `mode`, `excludeNsfw`, `trashed`, `sort`, `limit`, `page` |
| `GET /v1/chats/:chatId` | `chats` + `read` | `before` or `from`, `limit`, `maxChars` |
| `PATCH /v1/chats/:chatId` | `chats` + `manage` | `{ title?, favorite? }` |
| `POST /v1/chats/:chatId/move` | `chats` + `manage` | `{ chatFolderId: id \| "none" \| null }` |
| `POST /v1/chats/:chatId/trash` \| `/restore` | `chats` + `manage` | idempotent |
| `DELETE /v1/chats/:chatId` | `chats` + `manage` | from the trash only |
| `POST /v1/chats/trash/restore` \| `/purge` \| `/empty` | `chats` + `manage` | `{ chatIds }` / `{ chatIds?, olderThanDays? }` / — |
| `GET /v1/chats/folders` | `chats` + `read` | `{ folders, max }` |
| `POST /v1/chats/folders`, `/order`; `PATCH` / `DELETE /v1/chats/folders/:id?items=keep\|trash` | `chats` + `manage` | |

Every error body is `{ error: CODE, ...extra }`; see [Error Handling](Errors).
