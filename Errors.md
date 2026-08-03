# Error Handling

Every failed request throws an `ApiError` (or a subclass). Branch on the concrete
class or on `err.code`. All carry `.code`, `.httpStatus`, and `.details`.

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
    console.log('Blocked by moderation');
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
| `ScopeError` | 403 | `MISSING_SCOPE` | `requiredScope`, `scopes` |
| `InsufficientCreditError` | 402 | `INSUFFICIENT_CREDIT` | `costUsd`, `creditUsd`, `deficitUsd` |
| `SpendLimitError` | 402 | `KEY_SPEND_LIMIT_REACHED` | `costUsd`, `spentUsd`, `spendLimitUsd` |
| `TierError` | 403 | `*_NOT_ALLOWED_FOR_TIER`, `INSUFFICIENT_TIER` | — |
| `NsfwRejectedError` | 403 | `NSFW_REJECTED`, `NSFW_REFS_BLOCKED` | `nsfwRate` (rejected) / `blockedCreationIds` (refs) |
| `QueueLimitError` | 409 | `QUEUE_LIMIT_REACHED` | `maxPending`, `current` |
| `NotFoundError` | 404 | `CREATION_NOT_FOUND`, `QUEUE_ITEM_NOT_FOUND`, `NOT_FOUND`, `KEY_NOT_FOUND`, any code-less 404 | — |
| `RateLimitError` | 429 | (HTTP 429) | — |
| `ValidationError` | 400/409 | other 4xx — `INVALID_PROMPT`, `NO_FILE`, the similar-rejections `REGEN_UNSUPPORTED_TOOL` (raw upload / wallpaper-resize) and `REGEN_MISSING_SOURCE`/`REGEN_MISSING_PROMPT`, the clone rejections `CLONE_UNSUPPORTED_MEDIA` (video/gif) and `CREATION_HAS_NO_MEDIA`, and the drive 409s: `NOT_IN_TRASH` (delete before trash), `CREATION_IN_TRASH` (publish while trashed), `UPLOADED_NOT_PUBLISHABLE`, `DUPLICATE_IN_FOLDER` (same pixels, same folder) | — |
| `GenerationFailedError` | — | any non-`completed` terminal (`failed`/`cancelled`/`dismissed`/`timeout`) | `status`, `queueId` |
| `TimeoutError` | — | client-side wait deadline | `details.queueId` (no typed getter) |
| `ApiError` | any | anything else | — |

## Catching a specific case

Every server code rides a typed class, so a narrow catch stays readable:

```ts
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

- Idempotent **GET**s are retried automatically on `429`/`5xx` with exponential
  backoff (`maxRetries`, default 2).
- **Generation submits are never auto-retried** — they may charge. The SDK
  attaches an idempotency token so *your* retry of an identical call within a few
  seconds is de-duplicated server-side. Pass your own `clientToken` to control it.
