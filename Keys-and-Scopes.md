# Keys & Scopes

Every SDK call authenticates with an API key created in your dashboard
(**Integrations → API keys → + New key**). Keys look like
`2dai_sk_<id>_<secret>`; the secret is shown once at creation. The full
step-by-step (account → dashboard → dialog → storing the secret) is in
[Getting Started](Getting-Started#2-get-an-api-key). An account can hold up
to **20 active keys**.

## Scope → method matrix

| Scope | Unlocks |
|---|---|
| `read` | `me()`, `creations.list/get`, `queue.get/waitFor`, `folders.list`, all `cdn.*` downloads |
| `generate` | `generate.image/imageWithRefs/video`, `uploads.image` |
| `manage` | `creations.move/trash/restore/delete`, `folders.create/update/delete` |
| `publish` | `creations.publish/unpublish` |

Calling a method your key doesn't cover throws a **`ScopeError`**
(HTTP 403, `MISSING_SCOPE`) carrying `requiredScope` and the key's actual
`scopes` — e.g. a `read`-only key calling `generate.image()`:

```
403 { error: 'MISSING_SCOPE', requiredScope: 'generate', scopes: ['read'] }
```

## Spend caps

A key may carry a **spend cap** — a USD ceiling on what that one key can burn.
Your account credit is always the real limit; the cap just contains a single
integration.

```ts
const me = await client.me();
const k = me.key; // KeyContext
const remaining = k.spendLimitUsd === null
  ? me.creditUsd                                   // uncapped → account credit
  : Math.min(me.creditUsd, k.spendLimitUsd - k.spentUsd);
```

- Cap reached → generations throw **`SpendLimitError`** (HTTP 402,
  `KEY_SPEND_LIMIT_REACHED`) with `costUsd` / `spentUsd` / `spendLimitUsd`.
  The refusal happens **before any charge** — a cap of `0` blocks the very
  first generation:

  ```
  402 { error: 'KEY_SPEND_LIMIT_REACHED', costUsd: 0.07, spentUsd: 0, spendLimitUsd: 0 }
  ```
- Account credit too low → **`InsufficientCreditError`** with `deficitUsd`.
- Refunded generations (failures) are credited back to both the account and
  the key's `spentUsd`.

## Key hygiene

- One key per integration (laptop agent, CI, server) — so revoking one doesn't
  break the others, and the dashboard **Usage** tab attributes spend per key.
- Keys are create/revoke only: to rotate, create a new key, switch your
  integration, then revoke the old one.
- Revocation is instant — in-flight clients get HTTP 401
  `INVALID_API_KEY` (**`AuthError`**) on their very next call, including
  read-only ones like `me()`.
- Store secrets in env vars (`TWODAI_API_KEY`), never in code or client-side
  bundles you ship publicly.
