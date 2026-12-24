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
| `read` | `me()`, `creations.list/random/feed/get`, `queue.get/getMany/waitFor`, `folders.list`, `folders.groups.list`, `artisticStyles.list`, `uploads.checkDuplicate`, `stats.*`, `finance.tokenPrice/tiers`, all `cdn.*` downloads |
| `generate` | `generate.*` (image / refs / artistic style / wallpaper / video / similar), `uploads.image` / `uploads.audio`, `queue.cancel`, `creations.explainNsfw/scoreFaceRef/scoreCharacterRef` (their first, uncached call burns an LLM pass) — waiting for a generation (`wait: true`, the default) reads the queue, so it needs `read` too |
| `manage` | `creations.move/trash/restore/delete/clone/like/flagNsfw/reorder/batch`, `folders.create/update/delete`, `folders.groups.create/rename/update/remove` |
| `publish` | `creations.publish/unpublish` |
| `finance` | `finance.wallet/tier/lock/transactions/balanceHistory/creditHistory/creditSources` — read-only wallet data, **off by default** (see below) |
| `chats` + `read` | `chats.list/get`, `chats.folders.list` — your TIXI conversations, **off by default** ([TIXI chats](TIXI-Chats)) |
| `chats` + `manage` | `chats.update/move/trash/restore/delete/restoreMany/purge/emptyTrash`, `chats.folders.create/update/reorder/delete` |
| `studio` + `read` | `studio.workflows.list/get`, `studio.runs.quote/get/list/waitFor`, `studio.tasks.list/get`, `studio.folders.list` — **off by default** ([Studio](Studio)) |
| `studio` + `manage` | `studio.workflows.update/move/trash/restore/delete/batch/emptyTrash`, `studio.folders.create/update/reorder/delete`, `studio.tasks.delete`, `studio.tasks.update` with only `title` / `enabled: false` |
| `studio` + `generate` | `studio.runs.run/cancel/resume`, `studio.tasks.create`, `studio.tasks.update` with `enabled: true`, `trigger`, `inputBoxId`, `inputs` or `dailySpendCapUsd` (they spend) |

Calling a method your key doesn't cover throws a **`ScopeError`**
(HTTP 403, `MISSING_SCOPE`) carrying `requiredScope` and the key's actual
`scopes` — e.g. a `read`-only key calling `generate.image()`:

```
403 { error: 'MISSING_SCOPE', requiredScope: 'generate', requiredScopes: ['generate'], scopes: ['read'] }
```

`requiredScopes` lists every scope the route needs (`err.requiredScopes`) — two on the chats and Studio routes
(`chats` + `read`, `studio` + `generate`, …), one elsewhere (sent on every route since server 2.15.7);
`requiredScope` is the first one the key lacks.

A key with `generate` but not `read` can submit, not wait: use `{ wait: false }` and collect the job from a key that
has `read`. If it waits anyway, the submit is accepted (and charged) and the wait throws a `ScopeError`
(`requiredScope: 'read'`) that carries the job's `queueId` (SDK ≥ 3.7.0) — collect it, never submit it again.

## Opt-in areas: `finance`, `chats`, `studio`

These three scopes are **never** in a key's defaults and never added to an existing key: tick them when you mint the
key. `chats` and `studio` work with a verb — a key with `chats` but without `read` cannot read a chat.

**Bot, community and partner keys** (keys with a policy) are refused on all three areas, with or without the scope:
403 `KEY_POLICY_FORBIDDEN` (`KeyPolicyForbiddenError`) — the policy is checked before the scope (on the `finance`
routes since server 2.15.7; before, a policy key without `finance` got `MISSING_SCOPE`). That covers every `/v1/chats*` and `/v1/studio*`
route and the 7 `finance` routes (`/v1/wallet`, `/v1/account/tier`, `/v1/wallet/lock`, `/v1/wallet/transactions`,
`/v1/wallet/balance-history`, `/v1/wallet/credit-history`, `/v1/wallet/credit/sources`). `/v1/me`, `/v1/tiers` and
`/v1/token/price` are unchanged.

## The `finance` scope

`finance` unlocks the read side of your wallet — balance, tier, staking lock,
transaction history, balance/credit charts, credit sources. It exists as its
own scope because that data is more sensitive than your creation library, so
it follows two deliberate rules:

- **Opt-in, never default.** The key dialog never pre-selects it — a key only
  carries `finance` if you ticked it at mint time. Your existing keys don't
  gain it retroactively either; mint a new key when you want it.
- **Read-only, structurally.** There is no deposit, withdraw, swap or lock
  operation anywhere on the API-key surface — money mutations live in the
  dashboard, behind its own confirmations. A leaked `finance` key can
  therefore *see* your numbers, but there is no call it could make to move
  funds.

Two reads are deliberately outside the scope: `finance.tiers()` (the public
tier catalogue) and `finance.tokenPrice()` (the cached $2DAI quote) carry no
account data and only need `read`.

```
403 { error: 'MISSING_SCOPE', requiredScope: 'finance', scopes: ['read','generate'] }
```

The namespaces are documented in depth in [Stats & Wallet](Stats-and-Wallet).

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
- A key's secret and scopes are fixed at creation (only its label and spend cap can change): to rotate, or to
  change scopes, create a new key, switch your integration, then revoke the old one.
- Revocation is instant — in-flight clients get HTTP 401
  `INVALID_API_KEY` (**`AuthError`**) on their very next call, including
  read-only ones like `me()`.
- Store secrets in env vars (`TWODAI_API_KEY`), never in code or client-side
  bundles you ship publicly.
