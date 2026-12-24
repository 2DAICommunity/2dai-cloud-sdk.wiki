# Studio

`client.studio` looks at, organises, runs and schedules your existing AI Pro Studio workflows (SDK ≥ 3.6.0).

- **Scope:** the opt-in **`studio`** scope, never in a key's defaults, with a verb:

  | With `studio` | What it opens |
  |---|---|
  | `read` | list / get workflows, quote, runs, tasks |
  | `manage` | rename, favourite, lock, move, trash, restore, delete, batch, empty trash; task rename, turn off, delete |
  | `generate` | run, resume, cancel a run; task create, turn on, trigger, input box, inputs, daily cap |

  Scopes are fixed when a key is minted.
- **Personal keys only:** bot, community and partner keys get `KeyPolicyForbiddenError` (403 `KEY_POLICY_FORBIDDEN`).
- **Never:** nothing creates, duplicates or edits a workflow graph (a workflow PATCH, quote, run or resume body with
  `graph`, `nodes`, `links`… — and a task body with any of them or `revision` — answers 400
  `GRAPH_EDIT_NOT_ALLOWED` with `field`, nothing written), the raw graph is never sent, and there is no random draw
  (« Draw now », « Keep this pick »).
- Studio switched off → 503 `STUDIO_PAUSED` (`StudioPausedError`); a tier without Studio → 403
  `STUDIO_NOT_ALLOWED_FOR_TIER` (`TierError`). `runs.get` / `runs.list` / `runs.cancel` still answer, with `gate`.
- The Terms of Use never block a key. Scheduled tasks still skip their slots while the account's Terms are behind
  (`lastSkip.reason: 'account'`).
- `me().studio` (a key with `studio` and no policy): `available`, `gate`, `workflows`, `trashedWorkflows`,
  `maxWorkflows`, `maxToolsPerWorkflow`, `canUseTasks`, `tasks`, `activeTasks`, `maxTasks`, `liveRuns` (counts are
  `null` when the server could not read them).

## Workflows

```ts
const page = await client.studio.workflows.list({
  search: 'product',        // title (sent as q)
  workflowFolderId: 'none', // a Studio folder id, or 'none'
  favorite: true,
  sort: 'last-run',         // 'az' (default) | 'edited' | 'last-run'
  trashed: false,
  limit: 25, page: 1,
});
page.workflows; page.total; page.hasMore; page.counts; page.limits;

const d = await client.studio.workflows.get(workflowId);
d.workflow;     // the row: title, locked, revision, lastRunStatus, live, task, viewUrl…
d.boxes;        // each box: boxId, block, title, boxIndex (#2), category, from, prompt (≤ 300), folderId
d.inputs;       // the input / setting boxes a run may change, with each setting's key, type, value, options
d.issues;       // e.g. { code: 'FOLDER_GONE', message: 'Save to collection #2: Collection deleted — pick another.' }
d.task; d.activeRunId; d.recentRuns;
```

```ts
await client.studio.workflows.update(id, { title: 'Product shots', favorite: true, locked: true });
await client.studio.workflows.move(id, studioFolderId);   // null / 'none' = out
await client.studio.workflows.trash(id);     // stops its live run after the current step, pauses its task
await client.studio.workflows.restore(id);   // the task stays paused: turn it on again
await client.studio.workflows.delete(id);    // for good, from the trash only (409 NOT_IN_TRASH); deletes its task
await client.studio.workflows.batch('trash', [id1, id2]);   // 'trash' | 'restore' | 'delete', ≤ 100 → { done, failed }
await client.studio.workflows.emptyTrash();
```

## Runs

```ts
const inputs = { in1: { text: 'a neon fox' } };      // { [boxId]: { [settingKey]: value } } — this run only

const q = await client.studio.runs.quote(workflowId, { inputs });           // free, writes nothing
// q.totalUsd (ceiling), q.minUsd, q.upTo, q.steps, q.enoughCredit, q.keyHeadroomUsd, q.errors, q.warnings

const run = await client.studio.runs.run(workflowId, { inputs, maxCostUsd: 1 });
const done = await client.studio.runs.waitFor(run.runId);   // resolves on any end status
done.status;     // 'completed' | 'partial' | 'failed' | 'cancelled'
done.steps;      // boxId, status, costUsd, reused, queueId, error, creationIds, text
done.outputs;    // every creation the run made
```

- **The saved graph runs.** `revision` (optional) must be the current one, else 409 `STALE_REVISION`.
- `inputs`: only `input.*` / `setting.*` boxes and the keys of their settings (`d.inputs`), for this run only, never
  saved. A Collection box takes another Cloud collection: `{ [boxId]: { folderId: '…' } }`.
- `force: 'all'` runs every box again (no reuse); `force: [boxId, …]` regenerates those boxes.
- **The key follows the run.** Every paid step is charged through the key that started it: its spend cap, its Usage
  row; refunds go back to it. If the key is revoked or reaches its cap during the run, the next paid step fails and
  the run stops. A resume by key charges the rest to that key (`apiKeyId`); a resume from the web takes the run off
  its key. Who started the run (`startedBy`, `apiKeyLabel`) never changes on a resume.
- **`maxCostUsd` also holds during the run.** A paid step that would bring what the run charged past it is not
  submitted: that step fails `COST_ABOVE_MAX` (nothing charged for it) and the run stops like a lack of credit,
  resumable. A resume with its own `maxCostUsd` bounds what it charges from then on; a resume without one has no
  limit.
- One live run per workflow: a second `run` throws `RunInProgressError` (409, `err.runId`), uncharged.
- Refused before anything is charged: `CostAboveMaxError` (409, quote above `maxCostUsd`), `SpendLimitError` (402
  `KEY_SPEND_LIMIT_REACHED`, with `headroomUsd`), `InsufficientCreditError` (402), `FolderGoneError` (409, a Save to collection box
  files into a deleted collection: fixed in the Studio editor), 403 `BLOCK_LOCKED` (a box the tier does not open,
  with `requiredTierName`), 409 `TOO_MANY_STEPS`, `MEDIA_DAILY_LIMIT`, `RANDOM_SOURCE_EMPTY`, `INPUT_TRASHED`, 403
  `DAILY_QUOTA`, 400 `INVALID_INPUTS` / `INVALID_WORKFLOW`.

```ts
const { run: r, gate } = await client.studio.runs.get(runId);    // archived runs too
const { runs } = await client.studio.runs.list({ workflowId, active: true, limit: 20 });
await client.studio.runs.cancel(runId);                           // after the current step; queued steps refunded
await client.studio.runs.resume(runId, { maxCostUsd: 1 });        // re-runs what failed / was skipped / cancelled
```

`cancel` on a run that already ended answers 409 `NOT_ACTIVE` (with its `status`); `resume` answers 409
`NOT_RESUMABLE` when nothing is left to run (or a step is still finishing in the queue, `reason: 'row-live'`), and
409 `WORKFLOW_TRASHED` for a workflow in the trash.

`waitFor` polls every 3 s for 30 min by default (`intervalMs`, `timeoutMs`, `signal`); a read that fails for a moment
(network, 429, 5xx) is read again at the next tick (SDK ≥ 3.7.0), and past the deadline it throws `TimeoutError` with
`runId` while the run keeps going.

A run row also says how it started (`startedBy`: `manual`, `api`, `task`, `new-file` — a task run resumed by a key
stays a task run; `apiKeyLabel` only when started from the API), the key it is charged to (`apiKeyId`), its
costs (`costEstimateUsd`, `costChargedUsd`, `costRefundedUsd`, `netCostUsd`), `resumable`, `waitingForSlot`,
`stoppedBy` (a Stop box ended it, a success) and `viewUrl`.

## Tasks

One task per workflow. It runs the saved workflow by itself, in the account's name, bounded by its own daily cap —
never by a key's cap.

```ts
const { tasks, limits } = await client.studio.tasks.list();        // limits: maxTasks, minIntervalMinutes, cap range…
const t = await client.studio.tasks.create({
  workflowId,
  trigger: { kind: 'interval', everyMinutes: 60 },   // or { kind: 'daily', time: '09:00', timeZone: 'Europe/Paris' }
                                                     // or { kind: 'folder-new-file', folderId } + inputBoxId
  dailySpendCapUsd: 2,
  // enabled: false  — created ON by default, like the web
});
await client.studio.tasks.update(t.taskId, { enabled: false });               // manage
await client.studio.tasks.update(t.taskId, { trigger: { kind: 'interval', everyMinutes: 120 } });   // generate
await client.studio.tasks.update(t.taskId, { inputs: null });                 // null clears inputs / inputBoxId
await client.studio.tasks.delete(t.taskId);
```

- `title` and `enabled: false` need `manage`; `enabled: true`, `trigger`, `inputBoxId`, `inputs`, `dailySpendCapUsd`
  need `generate`.
- Only a changed trigger re-arms the next run; turning on resets the failure count; a new daily cap lifts a « cap
  reached » skip at once.
- A task's state: `enabled`, `nextRunAt`, `spentTodayUsd`, `waitingOnRunId`, `failureCount`, `pausedReason`
  (`failures`, `credit`, `spend-cap`, `account`, `trashed`…) with `pausedCode` / `pausedMessage`, `lastSkip`,
  `lastRun`.
- `enabled` must be a real boolean (`"false"`, `0`, `null` → 400 `INVALID_SCHEDULE`).
- Errors: 409 `TASK_EXISTS` (`taskId`), 409 `TOO_MANY_SCHEDULES`, 403 `SCHEDULES_NOT_ALLOWED_FOR_TIER`, 400
  `INVALID_TRIGGER` (`reason: 'loop'` = a Save to collection box writes into the watched collection), 400 `INVALID_SPEND_CAP`,
  409 `FOLDER_GONE`.

## Studio folders

Same contract as the chat folders ([TIXI chats](TIXI-Chats#chat-folders)), with `workflowFolderId`:

```ts
const f = await client.studio.folders.create({ title: 'Clients', color: 'amber' });
await client.studio.folders.reorder([f.workflowFolderId]);
await client.studio.folders.delete(f.workflowFolderId, { items: 'trash' });   // workflows to the trash: runs stop, tasks pause
```

## REST

| Method + path | Scope |
|---|---|
| `GET /v1/studio/workflows` (`workflowFolderId`, `favorite`, `q`, `sort`, `trashed`, `limit`, `page`), `GET /v1/studio/workflows/:workflowId` | `studio` + `read` |
| `PATCH /v1/studio/workflows/:workflowId`, `POST …/move` \| `/trash` \| `/restore`, `DELETE …`, `POST /v1/studio/workflows/batch`, `POST /v1/studio/workflows/trash/empty` | `studio` + `manage` |
| `POST /v1/studio/workflows/:workflowId/quote` | `studio` + `read` |
| `POST /v1/studio/workflows/:workflowId/run`, `POST /v1/studio/runs/:runId/cancel` \| `/resume` | `studio` + `generate` |
| `GET /v1/studio/runs` (`workflowId`, `active`, `limit`, `before`), `GET /v1/studio/runs/:runId` | `studio` + `read` |
| `GET /v1/studio/tasks` (`workflowId`), `GET /v1/studio/tasks/:taskId` | `studio` + `read` |
| `POST /v1/studio/tasks`, `PATCH /v1/studio/tasks/:taskId` | `studio` + `generate` / `manage` |
| `DELETE /v1/studio/tasks/:taskId` | `studio` + `manage` |
| `GET /v1/studio/folders` · `POST`, `/order`, `PATCH`, `DELETE ?items=keep\|trash` | `studio` + `read` · `studio` + `manage` |

In every error body, the web's `nodeId` / `nodeIds` are named `boxId` / `boxIds`. See [Error Handling](Errors).
