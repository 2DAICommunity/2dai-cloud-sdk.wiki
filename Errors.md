# Error Handling

Every failed request throws an `ApiError` (or a subclass). Branch on the concrete
class or on `err.code`. All carry `.code`, `.httpStatus`, and `.details`; once a generation was accepted, also
`.queueId` (see [A paid job is never lost](#a-paid-job-is-never-lost)).

```ts
import {
  InsufficientCreditError,
  SpendLimitError,
  NsfwRejectedError,
  ScopeError,
  ApiError,
} from '2dai-cloud-sdk';

try {
  await client.generate.image({ prompt: '…' });
} catch (err) {
  if (err instanceof InsufficientCreditError) {
    console.log('Top up — short by', err.deficitUsd);
  } else if (err instanceof SpendLimitError) {
    console.log('Key cap reached at', err.spendLimitUsd);
  } else if (err instanceof NsfwRejectedError) {
    console.log(err.message, err.termsUrl); // the reason + https://www.2dai.io/terms
  } else if (err instanceof ScopeError) {
    console.log('Key is missing scope:', err.requiredScope);
  } else if (err instanceof ApiError) {
    console.log(err.code, err.httpStatus);
  } else {
    throw err;
  }
}
```

## Reference

| Class | HTTP | Codes | Extra fields |
|---|---|---|---|
| `AuthError` | 401 | `INVALID_API_KEY`, `ACCOUNT_UNAVAILABLE`, any code-less 401 (e.g. CDN gate) | — |
| `ScopeError` | 403 | `MISSING_SCOPE` — `requiredScope` is `'finance'` on the wallet reads (an opt-in scope your key probably doesn't carry) | `requiredScope`, `requiredScopes` (every scope the route needs, e.g. `['studio', 'generate']`; SDK ≥ 3.6.0; sent on every route from server 2.15.7), `scopes` |
| `InsufficientCreditError` | 402 | `INSUFFICIENT_CREDIT` | `costUsd`, `creditUsd`, `deficitUsd` |
| `SpendLimitError` | 402 | `KEY_SPEND_LIMIT_REACHED` | `costUsd`, `spentUsd`, `spendLimitUsd`, `headroomUsd` (a Studio run refused before it starts; SDK ≥ 3.6.0) |
| `TierError` | 403 | `*_NOT_ALLOWED_FOR_TIER`, `INSUFFICIENT_TIER` (a `duration` you name above the tier; `generate.similar` steps down instead) | `requiredTier`, `requiredTierName` (the first tier that opens it), `tool` (`TOOL_NOT_ALLOWED_FOR_TIER`: `video` / `image` = a generation channel refused since server 2.9.0, before it `video-next` / `image-next`; else the tool id, `style-transfer`, …) or `quality`; `family` (`'video'` / `'image'`), `channel` and `engine` say where it was refused (SDK ≥ 3.4.0); `message` is a ready sentence (SDK ≥ 2.8.0) |
| `NsfwRejectedError` | 403 | `NSFW_REJECTED` (a prompt or an upload), `NSFW_REFS_BLOCKED` (a reference image), and any other answer that carries `termsUrl` (SDK ≥ 3.5.0) — see [Moderation refusals](#moderation-refusals) | `message` (the reason), `category`, `termsUrl` (SDK ≥ 3.5.0), `nsfwRate` (an upload) / `blockedCreationIds` (refs) |
| `QueueLimitError` | 409 | `QUEUE_LIMIT_REACHED` | `maxPending`, `current` |
| `NotFoundError` | 404 | `CREATION_NOT_FOUND`, `QUEUE_ITEM_NOT_FOUND`, `NOT_FOUND`, `KEY_NOT_FOUND`, `FOLDER_NOT_FOUND`, `GROUP_NOT_FOUND`, `CHAT_NOT_FOUND`, `WORKFLOW_NOT_FOUND`, `RUN_NOT_FOUND`, `SCHEDULE_NOT_FOUND` (a Studio task), any code-less 404 | — |
| `RateLimitError` | 429 | `HTTP_429` (the IP throttle: empty body, no `Retry-After`), `UPLOAD_IN_PROGRESS` (too many uploads at once on the account; `max`) | — |
| `DurationError` | 400 | `INVALID_DURATION` — the clip length is not one the channel renders (the retired 6 / 7 s included); a `ValidationError` (SDK ≥ 3.2.0) | `allowed` (the lengths of the channel, exact seconds), `channel`, `engine` (SDK ≥ 3.4.0) |
| `ValidationError` | 400/409/410/422 | other 4xx — `VIDEO_MODEL_UNAVAILABLE` / `IMAGE_MODEL_UNAVAILABLE` (the `next` channel is closed; the server's `message` says what to send instead), `INVALID_PROMPT` (empty prompt), `PROMPT_TOO_LONG` (over the account's `promptMaxChars`; carries `max`/`got`/`tier`/`next`), `NO_FILE`, `INVALID_MEDIA` (an upload the platform cannot read), `PROTECTED_MEDIA` (a DRM-protected upload — iTunes / FairPlay, CENC), `TOO_MANY_REFS` (a tool's strict ref cap; carries `max`/`got`), `INVALID_DIMENSION` (an unknown wallpaper `dimension`; `allowed` lists the accepted ids), the listing rejections `CONFLICTING_FILTERS` (two modes in one call), `RANDOM_NOT_SUPPORTED` (random on the trash, or with `mediaKind: 'audio'`), `INVALID_LIKE_FILTER` / `INVALID_MEDIA_KIND` (an unknown `likeFilter` / `mediaKind`; `allowed` lists the values), `NOT_FLAGGED` (`explainNsfw` on a clean row), `SCORE_PARSE_FAILED` (422, ref scoring), `NOT_PENDING` (409, `queue.cancel` after a worker picked the job up — current status in `details.status`), the similar-rejections `REGEN_UNSUPPORTED_TOOL` (raw upload / wallpaper-resize), `REGEN_MISSING_SOURCE`/`REGEN_MISSING_PROMPT` and `REGEN_REFS_UNAVAILABLE` (422, every identity reference of the row is unusable), the clone rejections `CLONE_UNSUPPORTED_MEDIA` (video/gif) and `CREATION_HAS_NO_MEDIA`, and the drive 409s: `NOT_IN_TRASH` (delete before trash), `CREATION_IN_TRASH` (publish while trashed), `UPLOADED_NOT_PUBLISHABLE`, `CLONE_NOT_PUBLISHABLE` (a copy of a creation that is not yours; server 2.15.7+), `IDEMPOTENT_RETRY` (409, a duplicate submit; `queueId` of the first job, server 2.15.7+), `QUEUE_IDS_REQUIRED` / `TOO_MANY_QUEUE_IDS` (`max`, `got`) / `INVALID_QUEUE_ID` (`queueId`) from `queue.getMany`, `INVALID_COLOR` (a folder-group colour outside the palette), `DUPLICATE_IN_FOLDER` (same pixels, same folder), `FOLDER_LIMIT_REACHED` / `GROUP_LIMIT_REACHED` (caps: 500 folders, 100 groups) | — |
| `GenerationFailedError` | — | any non-`completed` terminal (`failed`/`cancelled`/`dismissed`/`timeout`/`expired`) | `status`, `queueId`, `errorCode`, `errorMessage` (SDK ≥ 2.5.6 — see [below](#why-a-generation-failed)) |
| `TimeoutError` | — | `CLIENT_TIMEOUT` — the client-side wait deadline passed, also when the status could not be read until then (network, 429, 5xx; SDK ≥ 3.7.0). The job keeps running | `queueId` (`details.queueId`); `runId` from `studio.runs.waitFor` (SDK ≥ 3.6.0) |
| `KeyPolicyQualityError` | 403 | `KEY_POLICY_QUALITY` — the key's policy caps the preset; on video, a bot key and the Telegram bots stop at `high` (SDK ≥ 3.2.0) | `maxQuality`, `kind` (`'image'` / `'video'`); `message` says what to send instead |
| `KeyPolicyDurationError` | 403 | `KEY_POLICY_DURATION` — the key's policy caps the clip length you named; an omitted `duration` and `generate.similar` are brought under the cap (SDK ≥ 3.2.0) | `maxVideoDurationSec` |
| `GenerationPausedError` | 503 | `GENERATION_PAUSED` — submits are frozen for a short maintenance; nothing charged or queued, retry in a few minutes (SDK ≥ 3.2.0) | `message` |
| `KeyPolicyForbiddenError` | 403 | `KEY_POLICY_FORBIDDEN` — a bot, community or partner key (a key with a policy) on TIXI chats, Studio or a `finance` route, whatever its scopes (SDK ≥ 3.6.0; from server 2.15.7 a policy key without `finance` gets this too, no longer `MISSING_SCOPE`) | `message` |
| `RunInProgressError` | 409 | `RUN_IN_PROGRESS` — the workflow already has a live run; nothing charged (SDK ≥ 3.6.0) | `runId` |
| `CostAboveMaxError` | 409 | `COST_ABOVE_MAX` — the run's quote ceiling is above `maxCostUsd`; nothing charged (SDK ≥ 3.6.0) | `costUsd`, `maxCostUsd` |
| `FolderGoneError` | 409 | `FOLDER_GONE` — a Studio box files into a deleted collection, or a task watches one; fixed in the Studio editor (SDK ≥ 3.6.0) | `boxId`, `boxIds` |
| `TurnInProgressError` | 409 | `TURN_IN_PROGRESS` — TIXI is writing a reply in that chat (trash / delete refused) (SDK ≥ 3.6.0) | `message` |
| `StudioPausedError` | 503 | `STUDIO_PAUSED` — Studio is switched off for a while; nothing charged (SDK ≥ 3.6.0) | `reason` |
| `GraphEditNotAllowedError` | 400 | `GRAPH_EDIT_NOT_ALLOWED` — a body with a graph key (`graph`, `nodes`, `links`, … on a workflow PATCH, a quote, a run or a resume; also `revision` on a task); nothing written. A `ValidationError` (SDK ≥ 3.6.0) | `field` |
| `UnsupportedFieldError` | 400 | `UNSUPPORTED_FIELD` — a chat PATCH with `mode`, `nsfw`, `autoLaunch`, `thinking` (Extra Thinking) or `pinned`; nothing written. A `ValidationError` (SDK ≥ 3.6.0) | `fields` |
| `ApiError` | any | anything else — notably `KEY_POLICY_CHANNEL` (403, the key's `modelChannels` policy does not include the `videoModel` / `imageModel` channel asked; `channel`), `KEY_POLICY_TOOL` (403, the key's policy does not allow the tool; `tool`), `EXTERNAL_AUTHOR_FORBIDDEN` (403, `telegramUser` on a key that is not an official bot key), `INVALID_FOLDER` (403, upload `targetFolderId` you can't write to), `UPLOAD_BUSY` (503 with `retryAfterS`, the upload buffer is full — retry), `CDN_UNAVAILABLE` (503 with `retryAfterS`: the storage service is briefly unreachable and nothing was stored), `ASSISTANT_DISABLED` (503, TIXI switched off), `PRICE_UNAVAILABLE` (503, no cached token quote yet — retry later), `AUTH_UNAVAILABLE` (503 with `Retry-After: 5`, the key could not be checked right now — keep it and retry; idempotent calls retry by themselves), `MEMORY_BUSY` (503 with `Retry-After`, about 30 s — the file store is busy; idempotent calls such as downloads are retried automatically, see [Retries](#retries)), `WATERMARK_BUSY` (SDK ≥ 3.8.3: 503 with `Retry-After: 10`, the server's body « Video watermark failed, retry shortly » or « Image watermark failed, retry shortly » with `details.retryAfterS: 10`, so `err.details.details.retryAfterS` — a download whose watermark could not be applied this time; the creation is fine and nothing was charged; retried automatically too, see [Downloading](Downloading#busy-answers-and-retries); older SDKs put the server's sentence in `code`), and `RANDOM_NOT_SUPPORTED` thrown **client-side** (`httpStatus: 0`) when `random` is passed to `list` instead of using `creations.random()` | — |

## Moderation refusals

A prompt, an upload or a reference the moderation pass refuses throws a `NsfwRejectedError` (403). Nothing is
charged. The answer carries the reason and the Terms of Use:

| Field | What |
|---|---|
| `message` | The reason: one sentence per category, never your prompt, ending with « See the Terms of Use. » |
| `category` | The prohibited category when the server knows it (`politics`, `graphic_harm`, …); absent on a refusal of NSFW content while NSFW is off |
| `termsUrl` | The Terms of Use, always absolute: `https://www.2dai.io/terms` |
| `blockedCreationIds` | `NSFW_REFS_BLOCKED` only: the references that were refused |

```ts
try {
  await client.generate.image({ prompt });
} catch (err) {
  if (err instanceof NsfwRejectedError) {
    showNotice(`${err.message} ${err.termsUrl}`); // do not resubmit the same content
  } else throw err;
}
```

`category` and `termsUrl` are getters of `ApiError`, so every class reads them; they are `undefined` when the error
is not a refusal. A relative `/terms` sent by an older server is resolved on www.2dai.io. The same links, and the
community networks, are in [`me().links`](API-Reference#core-types).

## A paid job is never lost

A generation is charged when the server accepts the submit. From then on (SDK ≥ 3.7.0):

- a status read that fails for a moment while `generate.*({ wait: true })`, `queue.waitFor` or `studio.runs.waitFor`
  waits — a dropped connection, a 429 (the IP throttle), a 5xx, an API restart — is read again at the next tick until
  the deadline; past it the wait throws `TimeoutError`;
- every error a waiting `generate.*` throws carries the job's `queueId` (`err.queueId`, `err.details.queueId`): a
  `TimeoutError`, a `ScopeError` (a key with `generate` but not `read` cannot read the queue), an `AuthError` (the key
  was revoked meanwhile), an `ABORTED` abort, a `GenerationFailedError`.

When `err.queueId` is set the job exists and may be charged: collect it, never submit it again.

```ts
import { ApiError } from '2dai-cloud-sdk';

try {
  return await client.generate.video({ prompt, inputCreationId });
} catch (err) {
  if (err instanceof ApiError && err.queueId) return client.queue.waitFor(err.queueId);   // the same paid job
  throw err;                                                                              // refused: nothing charged
}
```

An error without `queueId` from a `generate.*` call means the submit itself was refused or never reached the server
(`TierError`, `InsufficientCreditError`, `ValidationError`, `RateLimitError`, …): nothing was charged. The one blind
spot is a submit whose reply is lost on the way back (`NETWORK_ERROR` / `TIMEOUT` with no `queueId`): it may have been
accepted. Send your own hex `clientToken` and resend the same body with the same token: the server answers 409
`IDEMPOTENT_RETRY` instead of charging twice, with the first job's `queueId` (your own only; server 2.15.7+). A waiting
call with your token (SDK ≥ 3.7.0) follows that job by itself; with `wait: false` read `err.queueId`. `generate.similar` takes a
`clientToken` too (SDK ≥ 3.7.0).

## Why a generation failed

A content-rated result (`nsfwFlagged: true`, `nsfwRate` 0.8 or 0.99) is **not** a failure: the job
completes and is charged, the creation is kept but masked in the owner's drive and cannot be
published — see [Content rating](Generating#content-rating). Only `NSFW_MAX_EXCEEDED` below is a rejection.

A job that ends `failed`, `timeout` or `expired` carries two fields (SDK ≥ 2.5.6),
on the `QueueState` from `queue.get` / `queue.waitFor` and on the
`GenerationFailedError` a blocking `generate.*` throws:

- `errorCode` — a stable machine code: **branch on this**.
- `errorMessage` — a readable sentence: **show this** to a person as is.

`error` keeps the raw outcome string, unchanged, for older code. A job you
cancelled carries neither field.

| `errorCode` | What happened | `errorMessage` (example) |
|---|---|---|
| `CAPACITY_FULL` | No render capacity was left for this job | No capacity left right now. You weren't charged — try again soon. |
| `EXPIRED` | The job waited its whole queue time without free capacity | No capacity was free in time. You weren't charged — try again soon. |
| `GENERATION_TIMEOUT` / `PROCESSING_TIMEOUT` | The render took too long and was stopped | Took too long and was stopped. You weren't charged — try a lower quality (or shorter clip). |
| `NSFW_MAX_EXCEEDED` | The result was filtered out (your Block NSFW setting, or the platform ceiling) | The result was filtered out by your Block NSFW setting. You weren't charged — … |
| `QUALITY_UNAVAILABLE` / `VIDEO_MODEL_UNAVAILABLE` / `IMAGE_MODEL_UNAVAILABLE` | That quality isn't available right now, or the job's channel closed before it ran | Max quality isn't available right now. You weren't charged. |
| `ENGINE_RETIRED` | The job was queued for an engine that has since been retired | Gen7 is retired. Run it again: it renders on Gen8.2. You weren't charged. |
| `INVALID_DURATION` | The clip length is no longer offered (a queued job from before a change of lengths) | That video length is no longer available. You weren't charged — pick another duration. |
| `TIER_DOWNGRADED` | Your tier no longer includes this engine, quality or length | Your tier no longer includes this option (engine, quality or length). You weren't charged — pick an available option or upgrade your tier. |
| `REFERENCE_FETCH_FAILED` | The reference images could not be loaded | The reference images could not be loaded. You weren't charged — try again in a moment. |
| `ARTISTIC_STYLE_NONE_ENABLED` / `ARTISTIC_STYLE_NO_REFS` | Artist Painter: no artistic style was available, or the chosen style has no images yet | No artistic style is available right now. You weren't charged — try again later. |
| `WALLPAPER_PRIMARY_MISSING` | The source image of a wallpaper resize was gone when the job ran | The source image for the resize is missing. You weren't charged — pick it again. |
| `NO_IMAGE_OUTPUT` / `NO_VIDEO_OUTPUT` | The render ended without a file | The render finished without a result. You weren't charged — please try again. |
| `VISION_UNAVAILABLE` | Moderation could not rate the finished render | Content moderation was unavailable when the render finished. You weren't charged — try again in a moment. |
| `ADMIN_CANCELLED` | The 2DAI team stopped the job after a render service issue | Stopped by the 2DAI team after a render service issue. You weren't charged — please try again. |
| `GENERATION_FAILED` | Anything else | Generation failed on our side. You weren't charged — please try again. |

Every one of these outcomes is refunded. `CAPACITY_FULL` and `EXPIRED` are
worth a retry a little later:

```ts
import { GenerationFailedError } from '2dai-cloud-sdk';

try {
  await client.generate.image({ prompt: 'a lighthouse at dusk' });
} catch (e) {
  if (e instanceof GenerationFailedError) {
    console.log(e.errorMessage ?? e.message);
    if (e.errorCode === 'CAPACITY_FULL' || e.errorCode === 'EXPIRED') scheduleRetry();
  } else throw e;
}
```

## Catching a specific case

Every server code rides a typed class, so a narrow catch stays readable:

```ts
import { ValidationError } from '2dai-cloud-sdk';

try {
  await client.creations.delete(c);
} catch (e) {
  if (e instanceof ValidationError && e.code === 'NOT_IN_TRASH') {
    await client.creations.trash(c);
    await client.creations.delete(c);
  } else throw e;
}
```

## Retries

- Every read is retried automatically on `429` / `5xx` / network errors with exponential
  backoff: up to `maxRetries` more attempts (default 2, so 3 in all), honouring a server `Retry-After` (capped at
  15 s per wait) — e.g. a `503 MEMORY_BUSY` or `503 WATERMARK_BUSY` on a download. A read is every
  GET (`artisticStyles.list` included since SDK ≥ 3.7.0) and the Studio quote, a POST that writes nothing.
- **Writes are never auto-retried**, generation submits above all — they may charge. *Your* retry
  of an identical call within a few seconds is de-duplicated server-side (409 `IDEMPOTENT_RETRY`). Pass
  your own hex `clientToken` (`[0-9a-f]{1,64}`) to control the window.
- A wait (`generate.*` with `wait: true`, `queue.waitFor`, `studio.runs.waitFor`) also reads again after a failed
  status read, until its own deadline (SDK ≥ 3.7.0).
