# REST API

Everything the SDK does is plain HTTP — use it from Python, Go, Rust, curl or
anything that speaks JSON. This page is the raw contract; if you're on
JavaScript or TypeScript, the [SDK](Getting-Started) wraps all of it (polling,
retries, typed errors) and you can skip this.

- **Base URL** — `https://api.2dai.io/v1`. The old `https://dapp.2dai.io:444/v1` keeps working.
- **Auth** — `Authorization: Bearer 2dai_sk_<keyId>_<secret>` on every request.
  Header only; there is no query-param or cookie fallback.
- **Content type** — `application/json` except `POST /v1/uploads`
  (`multipart/form-data`).
- **User-Agent** — optional, but it decides how your creations are *labelled*.
  See below.

Get a key in the dashboard: **Integrations → API keys**. See
[Keys & Scopes](Keys-and-Scopes) for the scope matrix and spend caps.

---

## User-Agent and the `source` label

Every creation carries a `source`, and the dashboard uses it to file your work:
Cloud Drive → Activities has an **SDK** collection and an **MCP** collection, and
the lightbox shows a matching origin pill. The server derives `source` from your
`User-Agent`.

| You send | `source` | Where it lands |
|---|---|---|
| `2dai-cloud-sdk/2.1.0` | `sdk` | SDK collection |
| `2dai-cloud-sdk/2.1.0 2dai-mcp-server/1.0.0` | `mcp` | MCP collection |
| `2dai-cloud-sdk/2.1.0 2dai-telegram-bot/1.0.0` | `bot` | Telegram (official bot only) |
| anything else, or nothing | `api` | SDK collection too (it lists `sdk` + `api`) |

```bash
curl -X POST https://api.2dai.io/v1/generate/image \
  -H "Authorization: Bearer $TWODAI_API_KEY" \
  -H "User-Agent: 2dai-cloud-sdk/2.1.0" \
  -H "Content-Type: application/json" \
  -d '{"prompt":"a lighthouse at dusk"}'
```

**Omitting it is fine.** The request succeeds, the generation runs, you are
charged the same, and the work shows in the same SDK collection. Only the row's
`source` differs: `api` instead of `sdk`, the honest label for a raw REST caller.

The token must be a **whole `name/version` word with a full `x.y.z` version**.
These do NOT match, and fall back to `api`:

```
2dai-cloud-sdk            ← no version
2dai-cloud-sdk/2.0        ← not x.y.z
2dai-cloud-sdk-fork/2.0.2 ← different name
my-app (uses 2dai-cloud-sdk)
```

Matching used to be a loose substring search, which mislabelled anything merely
*mentioning* the name; it is strict as of the 2026-07-29 API build. This is
attribution, never authorisation. No scope or price depends on it; the official
Telegram-bot token alone caps video quality at `high`. Forging a token gains
nothing: it mislabels your own work in your own drive.

---

## The one thing to understand: generation is asynchronous

A generate call **does not return an image**. It returns a `queueId`; you then
poll `GET /v1/queue/:queueId` until `status` is `completed`, at which point the
row carries `creationId`, `outputCdnId` and `downloadUrl`.

```bash
# 1 · submit
curl -X POST https://api.2dai.io/v1/generate/image \
  -H "Authorization: Bearer $TWODAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt":"a lighthouse at dusk","width":1456,"height":816}'
# → {"queueId":"a1b2…","status":"pending","quality":"max","costUsd":0.17}

# 2 · poll until completed
curl "https://api.2dai.io/v1/queue/a1b2…" \
  -H "Authorization: Bearer $TWODAI_API_KEY"
# → {"queueId":"a1b2…","status":"completed","creationId":"…","downloadUrl":"/cdn/file/…"}

# 3 · fetch the bytes (same bearer)
curl -L "https://api.2dai.io/cdn/file/<outputCdnId>" \
  -H "Authorization: Bearer $TWODAI_API_KEY" -o out.jpg
```

`downloadUrl` is relative and lives outside `/v1`: GET `https://api.2dai.io` + `downloadUrl`
(`https://api.2dai.io/cdn/file/…`), with the same bearer.

Poll every 2 s or so. Terminal statuses: `completed`, `failed`, `cancelled`,
`timeout`, `expired`, `dismissed`. Non-terminal: `pendingCharge`, `pending`,
`processing`. A job waiting for render capacity stays `pending` (it can also go
from `processing` back to `pending`) — keep polling.

A `failed`, `timeout` or `expired` job also returns `errorCode` (a stable code to
branch on) and `errorMessage` (a readable sentence to show), next to the raw
`error`:

```json
{ "queueId": "a1b2…", "status": "failed", "error": "GENERATION_FAILED: …",
  "errorCode": "CAPACITY_FULL",
  "errorMessage": "No capacity left right now. You weren't charged — try again soon." }
```

The codes are listed in [Errors → Why a generation failed](Errors#why-a-generation-failed).

---

## Errors

Every error is JSON with an `error` code, sometimes plus context fields:

```json
{ "error": "KEY_SPEND_LIMIT_REACHED", "costUsd": 0.07, "spentUsd": 5, "spendLimitUsd": 5 }
```

These can come back from **any** endpoint:

| HTTP | Code | Meaning |
|---|---|---|
| 401 | `INVALID_API_KEY` | Bad, malformed or revoked key |
| 401 | `ACCOUNT_UNAVAILABLE` | The account is banned, deleted, its email not validated, or the Terms of Use never accepted |
| 403 | `MISSING_SCOPE` | Key lacks the scope; body carries `requiredScope`, `requiredScopes` (every scope the route needs; on every route since server 2.15.7) and `scopes` |
| 403 | `KEY_POLICY_FORBIDDEN` | A bot, community or partner key (a key with a policy) on `/v1/chats*`, `/v1/studio*` or a `finance` route, whatever its scopes (checked before the scope since server 2.15.7) |
| 503 | `AUTH_UNAVAILABLE` | The key could not be checked right now (`Retry-After: 5`); keep the key and retry |
| 429 | *(empty body)* | Your IP is throttled (repeated auth failures and 404s, see [Limits](#limits-worth-knowing)); wait and retry |

Per-endpoint codes are listed below. [Error Handling](Errors) maps them to the
SDK's typed classes.

A **moderation refusal** (`403 NSFW_REJECTED` on a prompt or an upload, `403 NSFW_REFS_BLOCKED` on a reference
image) is uncharged and always carries the reason and the Terms of Use:

```json
{ "error": "NSFW_REJECTED", "stage": "intent", "rate": 1, "cap": 0.8, "category": "politics",
  "message": "Refused: 2DAI does not generate content about politics (real politicians, elections, propaganda). Repeated attempts can lead to a ban. See the Terms of Use.",
  "termsUrl": "https://www.2dai.io/terms" }
```

`message` is one sentence per category and never repeats the prompt; `category` is present when the refused content
is prohibited and its category known; `termsUrl` is absolute on `/v1` (the web app gets the relative `/terms`). Show
`message` with the link, and do not resubmit the same content.

> JSON responses omit keys whose value is undefined — treat every optional field
> as "may be absent" rather than "may be null".

---

## Account

### `GET /v1/me` — scope `read`

No parameters.

```json
{
  "userId": "…",
  "username": "your-name",
  "creditUsd": 42.5,
  "tier": "tier5",
  "canDisableWatermark": true,
  "quality": { "ultraImage": true, "ultraVideo": true, "ultimateImage": true, "ultimateVideo": true },
  "qualities": {
    "image": [ { "id": "max", "name": "Max", "description": "Recommended · …", "allowed": true, "recommended": true }, … ],
    "video": [ { "id": "high", "name": "High", "description": "Recommended · Cleaner motion and clean sound — the best balance of detail and render time.", "outputFps": 24, "allowed": true, "recommended": true }, … ],
    "videoNext": [],
    "imageNext": []
  },
  "videoDurations": [ { "value": 1, "label": "1s", "locked": false }, { "value": 5, "label": "5s", "locked": false, "recommended": true },
                      { "value": 8, "label": "8s", "locked": false }, { "value": 10, "label": "10s", "locked": false }, … ],
  "defaultVideoDuration": 5,
  "canUseVideo": true,
  "videoDurationsNext": [],
  "canUseImageNext": false,
  "modelChannels": { "video": { "default": "gen8", "next": null }, "image": { "default": "gen8", "next": null } },
  "modelLabels": { "video": { "default": { "engine": "gen8", "family": "Gen8", "label": "Gen8.3" }, "next": null },
                   "image": { "default": { "engine": "gen8", "family": "Gen8", "label": "Gen8.3" }, "next": null } },
  "channels": {
    "video": { "default": { "engine": "gen8", "family": "Gen8", "label": "Gen8.3", "allowed": true,
                            "qualities": [ … same as qualities.video … ], "durations": [ … same as videoDurations … ],
                            "defaultDuration": 5, "refs": { "max": 7, "firstFrame": true },
                            "audio": { "output": true, "reference": true, "uses": ["music", "voice"] },
                            "aspectRatios": true, "outputFps": 24, "negativePrompt": true, "traits": "…" },
               "next": null },
    "image": { "default": { "engine": "gen8", "family": "Gen8", "label": "Gen8.3", "allowed": true,
                            "qualities": [ … same as qualities.image … ], "refs": { "max": 6 }, "negativePrompt": true, "traits": "…" },
               "next": null }
  },
  "promptMaxChars": 20000,
  "key": { "keyId": "a1b2c3d4", "label": "CI renderer",
           "scopes": ["read","generate","manage","publish"],
           "spendLimitUsd": null, "spentUsd": 1.36,
           "modelChannels": ["default", "next"] },
  "styles": {
    "image": [{ "id": "raw", "name": "Raw", "description": "…" }, { "id": "realistic", "name": "Realistic", "description": "…" }, "…"],
    "video": [{ "id": "raw", "name": "Raw", "description": "…" }, { "id": "cinematic", "name": "Cinematic", "description": "…" }, "…"]
  },
  "links": {
    "website": "https://www.2dai.io",
    "terms": "https://www.2dai.io/terms",
    "privacy": "https://www.2dai.io/privacy",
    "socials": [
      { "id": "telegram", "name": "Telegram", "description": "Chat, free /gen bot, support", "url": "https://t.me/Token2dAI" },
      { "id": "x", "name": "X", "description": "News, launches, drops", "url": "https://x.com/2DAICommunity" },
      { "id": "instagram", "name": "Instagram", "description": "Art and series", "url": "https://www.instagram.com/2dai.io/" },
      { "id": "youtube", "name": "YouTube", "description": "Videos and sagas", "url": "https://www.youtube.com/@2DAICommunity" },
      { "id": "reddit", "name": "Reddit", "description": "r/2DAI", "url": "https://www.reddit.com/r/2DAI/" },
      { "id": "tiktok", "name": "TikTok", "description": "Short clips", "url": "https://www.tiktok.com/@2daicommunity" }
    ]
  }
}
```

`links` holds the public 2DAI links, every URL absolute: the website, the Terms of Use (the link a moderation refusal
carries), the privacy policy and every community network the site lists, in its order. Show them from here instead of
hard-coding them.

A key with the `studio` scope and no key policy also gets `studio`: `{ available, gate, workflows, trashedWorkflows,
maxWorkflows, maxToolsPerWorkflow, canUseTasks, tasks, activeTasks, maxTasks, liveRuns }` (counts `null` when the
server could not read them). See [Studio](Studio).

`spendLimitUsd: null` means uncapped. Your account credit is always the real
limit. `qualities` carries, per channel, the presets of the engine behind it with
the tier lock resolved (`allowed`) and the platform recommendation (`recommended`:
image `max`, video `high`); pick from it instead of discovering locks with a 403
at submit. `videoDurations` lists the lengths of the default channel in exact
seconds (`value` = `label`), with `locked` and `defaultVideoDuration` following the
same idea. `modelChannels` names the engine behind each channel and `modelLabels`
its display name. `channels` (server 2.9.0) describes each channel's engine in one place: the same presets and
lengths as the flat keys, plus what the flat keys do not say — `refs.max` (it counts the first frame when
`firstFrame` is true: 7 on Gen8 video = the first frame plus up to 6 `refCreationIds`), `audio`, `aspectRatios`,
`outputFps` (the single-pass rate; each video preset also carries its own `outputFps`, 24 or 48), `negativePrompt`, and `allowed` (tier gate, key channel policy and engine access resolved); `null` = the
channel is closed. Every flat key stays, with its value. The `next` keys (`qualities.videoNext` / `imageNext`,
`videoDurationsNext`, `defaultVideoDurationNext`, `canUseImageNext`) describe the
channel kept for the next engine. The next channel closed on 2026-11-11, so they are
empty (`[]`, `false`, absent) and `modelChannels.*.next` is `null` — the state shown
above — until an engine opens it. A key with a policy also reports its ceilings in
`key`: `maxQuality`, `maxVideoQuality` (High at most for a bot key and for the
Telegram bots) and `maxVideoDurationSec`; above them a submit answers
`403 KEY_POLICY_QUALITY` / `403 KEY_POLICY_DURATION`, uncharged, while an `auto` quality, an omitted `duration` and
`generate/similar` are brought under them.

---

## Generation

Every submit endpoint returns the same shape:

```json
{ "queueId": "…", "status": "pending", "quality": "max", "costUsd": 0.17 }
```

`quality` is the preset the server resolved; a video submit adds `duration`, the length it queued, in seconds (a
derived `similar` may step it down, see below); `costUsd` is present only when the call was charged.

### Engines, channels and tiers

`/v1/generate/image` and `/v1/generate/video` run on the **default channel**, served by the Gen8 engines
(`modelChannels` / `modelLabels` on `GET /v1/me`). `next` (`imageModel` / `videoModel`) is kept for the next
engine. The next channel closed on 2026-11-11: it answers `400 IMAGE_MODEL_UNAVAILABLE` /
`400 VIDEO_MODEL_UNAVAILABLE`, uncharged, with a `message`, until an engine opens it (see `modelChannels`). Leave
both fields out. Wallpaper resize keeps its own engine.

Presets and video lengths open by tier; `GET /v1/me` resolves them for the account (`qualities`,
`videoDurations`). Reference at the time of writing:

| Tier | Image presets | Video presets | Video lengths |
|---|---|---|---|
| Guest | `fast`, `normal` | — (no video) | — |
| Explorer | + `high` | `fast` | 1, 5 s |
| Holder | + `max` | + `normal` | + 8 s |
| Believer | + `ultra` | + `high` | + 10 s |
| Supporter | + `ultimate` | `fast`, `normal`, `high` | + 12 s |
| Founder | every preset | + `max`, `ultra`, `ultimate` | + 15, 17, 20 s |

The reference tools (character-ref, smart-edit, style-transfer, artist painter) follow the image column;
style-transfer and Artist Painter open at Explorer (`403 TOOL_NOT_ALLOWED_FOR_TIER` below). The audio reference (an
uploaded MP3) opens with video, at Explorer.

### `POST /v1/generate/image` — scope `generate`

| Field | Req | Type | Default | Notes |
|---|---|---|---|---|
| `prompt` | ✅ | string | — | non-empty, ≤ `promptMaxChars` of the account (tier ladder 1,500 → 20,000) — `PROMPT_TOO_LONG` otherwise |
| `imageModel` | | string | `default` | leave it out. `next` is kept for the next engine (see [above](#engines-channels-and-tiers)) |
| `style` | | string | `auto` | `auto` lets the server pick; `raw` disables styling |
| `quality` | | string | `auto` | `fast`, `normal`, `high`, `max`, `ultra`, `ultimate` — every preset above `normal` is tier-gated (see the tier table) — `auto` picks by tier: Guest `normal`, Explorer `high`, Holder and up a weighted draw over `max` / `ultra` / `ultimate` (3 / 2 / 1) limited to what your tier allows. Recommended: `max`; `ultimate` for the highest resolution. `max`, `ultra` and `ultimate` finish with a model upscale (two passes). Priced on render time; each preset's `description` is in `qualities.image` of `GET /v1/me` |
| `aspectRatio` | | string | — | `auto` (the server picks the ratio from the prompt) or a preset: `1:1`, `3:2`, `4:3`, `16:9`, `21:9`, `2:3`, `3:4`, `9:16`, `9:19.5`. Explicit `width` / `height` win |
| `width` / `height` | | number | 1024 | clamped 1–8192; they set the shape, the preset decides the output resolution |
| `negativePrompt` | | string | — | ≤ `promptMaxChars` of the account; optional — applied at every preset |
| `enhanced` | | boolean | `false` | rewrite the prompt with TIXI (the 2DAI prompt agent) before generating; ~2 s, no extra credit. Your text stays in `prompt`, the rewrite lands in `finalPrompt` |
| `allowNSFW` | | boolean | `false` | requires the tier that permits it |
| `refCreationIds` | | string[] | — | up to 6, kept natively (strict — see below); each reference adds 7 % of the preset price |
| `clientToken` | | string | derived | idempotency; `[0-9a-f]{1,64}` |

Endpoint-specific errors: `400 IMAGE_MODEL_UNAVAILABLE` (the `next` channel is closed; `message` says what to
send instead), `403 KEY_POLICY_CHANNEL` (the key's policy stops at `default`), `403 QUALITY_NOT_ALLOWED_FOR_TIER`,
`403 KEY_POLICY_QUALITY` (`maxQuality` of the key).

### Reference caps (strict)

Every tool caps its reference list, and the caps are enforced **strictly**:
exceeding one is a `400 { "error": "TOO_MANY_REFS", "max": …, "got": … }`
before any charge, rather than a silent trim.

| Endpoint / tool | Max refs |
|---|---|
| `generate/image` (`refCreationIds`) | 6 |
| `character-ref` | 6 |
| `style-transfer` | 6 |
| `smart-edit` | 6 (refs[0] = the image to edit) |
| `generate/artistic-style` (`refCreationIds`) | 6 |
| `generate/wallpaper` (`refCreationIds`) | 3 |
| `generate/video` | the first frame + 6 (`inputCreationIds` up to 7) |

### `POST /v1/generate/image-with-refs` — scope `generate`

| Field | Req | Type | Notes |
|---|---|---|---|
| `tool` | ✅ | enum | `character-ref` \| `style-transfer` \| `smart-edit` — `face-ref` was merged into `character-ref` (400 `INVALID_TOOL` since 2026-10) |
| `refCreationIds` | ✅ | string[] | ≥ 1; per-tool caps above. `smart-edit`: refs[0] is the image to **edit**, further refs are visual support |
| `prompt` | ✅ | string | required in practice for all tools; for `smart-edit` it is the edit instruction |
| `quality`, `width`, `height`, `allowNSFW`, `clientToken` | | | as above |
| `extractionDirective` | | enum | style-transfer only: `style` (default) \| `composition` \| `styleAndComposition` |

> There is no `enhanced` field here: **character-ref always runs TIXI**
> server-side (their directives are built around it), so expect the same ~2 s of
> prompt-rewriting latency whether you ask for it or not. Style-transfer runs a
> two-step TIXI pass of its own.

Endpoint-specific errors: `400 INVALID_TOOL`, `400 REFS_REQUIRED`,
`400 TOO_MANY_REFS` (with `max` / `got`), `403 TOOL_NOT_ALLOWED_FOR_TIER`,
`400 INVALID_EXTRACTION_DIRECTIVE`.

### `GET /v1/artistic-styles` — scope `read`

The curated artistic styles Artist Painter paints in (the SDK's `artisticStyles.list()`):

```json
{ "artisticStyles": [ { "id": "…", "title": "…", "blurb": "…",
                        "thumbnailCreationId": "…", "thumbnailCdnId": "…", "thumbnailCdnExt": "jpg" } ] }
```

Pass an `id` as `artisticStyleId` below; fetch a vignette with `GET /cdn/file/<thumbnailCdnId>`.

### `POST /v1/generate/artistic-style` — scope `generate`

Artist Painter: paint your subject as a new work in a curated artistic style.

| Field | Req | Type | Default | Notes |
|---|---|---|---|---|
| `prompt` | | string | — | the subject; a `prompt` or at least one `refCreationIds` entry is required |
| `artisticStyleId` | | string | `auto` | an `id` from `GET /v1/artistic-styles`, or `auto` to let the server pick the best match for the prompt |
| `refCreationIds` | | string[] | — | up to 6 subject images |
| `quality` | | string | `auto` | as on `generate/image` (the image presets of the tier table) |
| `width` / `height` | | number | 1024 | the output size, clamped 1–8192 |
| `aspectRatio` | | string | — | `auto` or a preset (1:1 · 3:2 · 4:3 · 16:9 · 21:9 · 2:3 · 3:4 · 9:16 · 9:19.5) that sets `width` / `height` when you send neither; explicit `width` / `height` win; an unknown preset is `400 INVALID_ASPECT_RATIO` |
| `allowNSFW`, `clientToken` | | | | as above |

Billed like style-transfer (one extra LLM pass, then the render); works are unsigned unless the prompt asks for a
signature. Endpoint-specific errors: `400 ARTIST_PAINTER_NEEDS_PROMPT_OR_REF` (no prompt and no ref),
`400 ARTISTIC_STYLE_REQUIRED` (an `artisticStyleId` that is neither `auto` nor a style id), `400 TOO_MANY_REFS`
(with `max` / `got`), `403 TOOL_NOT_ALLOWED_FOR_TIER` (`tool: "artist-painter"`; the tool opens at Explorer).

### `POST /v1/generate/wallpaper` — scope `generate`

Wallpaper-resize: expand a stored creation into a wallpaper dimension.

| Field | Req | Type | Notes |
|---|---|---|---|
| `inputCreationId` | ✅ | string | the creation to expand/resize |
| `dimension` | ✅ | string | `standard` \| `photo` \| `widescreen` \| `ultrawide` (landscape, each with its own price); also accepted, at the `standard` price: `square`, `portraitphoto`, `portraitstandard`, `portraitwidescreen`, `phonefullscreen`. Any other id: `400 INVALID_DIMENSION`, uncharged |
| `refCreationIds` | | string[] | up to 3 extra soft-conditioning refs |
| `prompt` | | string | optional guidance for the expansion |
| `allowNSFW`, `clientToken` | | | as above |

Quality is forced to **Ultra** server-side (there is no quality field), same
as the studio's tool. Endpoint-specific errors: `400 INPUT_CREATION_REQUIRED`,
`400 MISSING_DIMENSION`, `400 INVALID_DIMENSION` (`message`, and `allowed`: the accepted ids), `400 TOO_MANY_REFS`.

```json
{ "error": "INVALID_DIMENSION",
  "message": "Unknown wallpaper dimension \"4k\". Allowed: square, photo, standard, widescreen, ultrawide, portraitphoto, portraitstandard, portraitwidescreen, phonefullscreen.",
  "allowed": ["square", "photo", "standard", "widescreen", "ultrawide", "portraitphoto", "portraitstandard", "portraitwidescreen", "phonefullscreen"] }
```

### `POST /v1/generate/video` — scope `generate`

| Field | Req | Type | Default | Notes |
|---|---|---|---|---|
| `inputCreationId` | ✅ | string | — | the still to animate: the opening frame |
| `videoModel` | | string | `default` | leave it out. `next` is kept for the next engine (see [above](#engines-channels-and-tiers)) |
| `prompt` | | string | auto | with `style: "raw"`, the scenario — opening frame, shots in order, the sound you expect. Empty on `raw` or `auto`: the clip runs the **Action** style, exactly as if you had sent `style: "action"` (TIXI writes the brief from the first frame); empty on another style: that style's own motion line |
| `enhanced` | | boolean | `false` | with `style: "raw"`, TIXI writes the full brief (shots, pictures, sound) from the prompt; a prompt starting with `tixi ` adds a thinking pass. Every other style (and `auto`) runs TIXI anyway and cannot switch it off. No extra credit |
| `style` | | string | `auto` | motion styles |
| `quality` | | string | `auto` | a preset `qualities.video` allows (see the tier table). `auto` takes `high` when the tier allows it, otherwise the best of `normal` / `fast`, and never `ultra` / `ultimate`. Recommended: `high`. `max`, `ultra` and `ultimate` finish with a model upscale (two passes) |
| `duration` | | number | `5` | exact seconds: one of `videoDurations` from `GET /v1/me` (1, 5, 8, 10, 12, 15, 17, 20, opened by tier); any other value — the retired `6` / `7` / `6.5` / `7.5` included — is a `400 INVALID_DURATION` with `allowed`, uncharged. 5 s is recommended. The clip renders at the length asked, at 24 fps, with sound (almost none at 1 s); the creation's measured `duration` runs up to about 0.25 s longer (a 1 s clip about 1.6 s) |
| `inputCreationIds` | | string[] | — | the references after the first frame (characters, props, places): with `inputCreationId`, up to 6 more; alone, the first frame then up to 6 (7 in all). Each one past the first frame adds 5 % of the price; `400 TOO_MANY_REFS` above the cap (the SDK sends its `refCreationIds` here) |
| `aspectRatio` | | string | `auto` | `auto` keeps the first frame's ratio, or `1:1`, `3:2`, `4:3`, `16:9`, `21:9`, `2:3`, `3:4`, `9:16`, `9:19.5` |
| `audioCreationId` | | string | — | one of your uploaded MP3s (`POST /v1/uploads`) as the audio reference; counts as one more reference for the price. `400 INVALID_AUDIO_REF` when the creation is not an audio file, `404 CREATION_NOT_FOUND` when it is not yours |
| `audioUse` | | string | `music` | `music` = soundtrack / sound design · `voice` = a voice sample the speaking character follows |
| `frameInterpolation` | | boolean | `false` | deprecated, ignored — the preset sets the frame rate (24 fps, 48 on `max` / `ultra` / `ultimate`) |
| `allowNSFW`, `clientToken` | | | as above |

The price follows the render time, which grows faster than the length (8 s ≈ 1.7–2.2×, 10 s ≈ 2.2–3.4×, 20 s ≈
6–12× the 5 s price, higher presets at the top of each range), +5 % per reference after the first frame, the audio
reference included. A clip renders for minutes: poll `GET /v1/queue/:queueId` rather than submitting again.

Endpoint-specific errors: `400 INPUT_CREATION_REQUIRED`,
`400 INVALID_INPUT_CREATION_ID`, `400 INVALID_DURATION` (`allowed`, `family`, `channel`, `engine`), `400 INVALID_ASPECT_RATIO` (`allowed`),
`400 TOO_MANY_REFS`,
`400 VIDEO_MODEL_UNAVAILABLE` (the `next` channel is closed; `message` says what to send instead),
`403 TOOL_NOT_ALLOWED_FOR_TIER` (no video below Explorer), `403 INSUFFICIENT_TIER`
(a `duration` you name above the tier; a derived `similar` steps down instead), `403 QUALITY_NOT_ALLOWED_FOR_TIER` (a preset above the tier),
`403 KEY_POLICY_QUALITY` / `403 KEY_POLICY_DURATION` (the key's `maxVideoQuality` / `maxVideoDurationSec`),
`400 INVALID_AUDIO_REF` / `400 AUDIO_TOO_LONG` / `400 AUDIO_REF_NEXT_ONLY` (the audio reference; the last one only
when the engine behind the channel renders no sound).

### `POST /v1/generate/similar` — scope `generate`

Body: `{ "creationId": "…", "clientToken"?: "<hex 1-64>" }` (the token is honoured since server 2.15.7, as on the
other submits). The server re-derives the original tool's
submit from the stored row (prompt, style, quality, dimensions, references)
and queues it like any other generation — same ticket response, same pricing,
same gates, and the per-key spend cap applies. The new creation records its
parent in `retriedFromCreationId`. A length or preset the account can no longer submit never ends in a 403: the clip
steps down to the longest length the tier and the key allow (the answer's `duration` says which), a locked preset
replays as `auto`. It replays on the engine that serves the source's kind today: a clip rendered on
an older engine comes back with sound at the Gen8 length nearest to its rendered length, and a row from the `next`
channel replays on the default channel.

Endpoint-specific errors: `400 MISSING_CREATION_ID`,
`404 CREATION_NOT_FOUND` (unknown, not yours, or deleted),
`400 CREATION_UNAVAILABLE` (in trash),
`400 REGEN_UNSUPPORTED_TOOL` (raw upload or wallpaper-resize row),
`400 REGEN_MISSING_SOURCE` / `400 REGEN_MISSING_PROMPT` (the stored row lacks
what the tool needs), `422 REGEN_REFS_UNAVAILABLE` (a character-ref row
whose identity references are all in the trash, deleted, or no longer visible).

Every submit answers `{ queueId, status: "pending", quality, duration?, costUsd? }` — `quality` is the preset the
server resolved (what `auto` chose, and what `costUsd` was priced on), `duration` the length a video job queued.

### Errors shared by all submits

- `404 CREATION_NOT_FOUND { missingCreationIds }` — an `inputCreationId`, `refCreationIds` entry or
  extraction ref names a creation that does not exist, or a picture reference that is in the trash,
  deleted, or not visible to the account (neither yours nor public). Refused before any charge.

| HTTP | Code | Extra fields |
|---|---|---|
| 400 | `INVALID_PROMPT`, `INVALID_STYLE`, `INVALID_QUALITY` | — |
| 402 | `INSUFFICIENT_CREDIT` | `costUsd`, `creditUsd`, `deficitUsd` |
| 402 | `KEY_SPEND_LIMIT_REACHED` | `costUsd`, `spentUsd`, `spendLimitUsd` |
| 403 | `QUALITY_NOT_ALLOWED_FOR_TIER` | `quality`, `family`, `channel`, `engine`, `requiredTier`, `requiredTierName`, `message` |
| 403 | `TOOL_NOT_ALLOWED_FOR_TIER` | `tool` (`video` / `image` = a generation channel refused, with `family`, `channel` and `engine` — since server 2.9.0, before it `video-next` / `image-next`; else the tool id: `style-transfer`, `artist-painter`), `requiredTier`, `requiredTierName`, `message` |
| 403 | `INSUFFICIENT_TIER` | `family`, `channel`, `engine`, `requiredTier`, `requiredTierName`, `message` — a `duration` above the tier |
| 403 | `KEY_POLICY_CHANNEL` | `channel` — the key's `modelChannels` policy does not include it |
| 403 | `KEY_POLICY_QUALITY` | `maxQuality`, `kind` (`image` / `video`), `message` — the key's policy caps the preset (video: `high` at most for a bot key and for the Telegram bots) |
| 403 | `KEY_POLICY_DURATION` | `maxVideoDurationSec` — the key's policy caps the clip length |
| 403 | `KEY_POLICY_TOOL` | `tool` — the key's policy does not allow this tool |
| 403 | `EXTERNAL_AUTHOR_FORBIDDEN` | — `telegramUser` on a key that is not an official bot key |
| 403 | `NSFW_REJECTED` | `stage`, `rate`, `cap`, `message` (the reason), `category` (prohibited only), `termsUrl` — the prompt was refused, uncharged; see [Errors](#errors) |
| 403 | `NSFW_REFS_BLOCKED` | `blockedCreationIds`, `message`, `category`, `termsUrl` — a reference image is rated over the account's cap |
| 409 | `QUEUE_LIMIT_REACHED` | `maxPending`, `current` |
| 409 | `IDEMPOTENT_RETRY` | `queueId` (server 2.15.7+) — your identical retry was de-duplicated; `queueId` names the first job when it is yours: poll it instead of submitting again |
| 413 | `STORAGE_QUOTA_EXCEEDED` | `bytesUsed`, `quotaBytes` |
| 429 | *(empty body)* | — your IP is throttled; nothing was queued or charged |
| 503 | `PRICING_UNAVAILABLE` | `message` — no price for this engine right now; nothing charged |
| 503 | `GENERATION_PAUSED` | `message` — submits are frozen for a short maintenance; nothing charged, retry in a few minutes |

Both credit errors fire **before** any charge.

### `GET /v1/queue/:queueId` — scope `read`

```json
{
  "queueId": "…", "status": "completed", "quality": "max", "imageModel": "default", "imageEngine": "gen8",
  "costUsd": 0.17, "creationId": "…", "outputCdnId": "…", "downloadUrl": "/cdn/file/…",
  "createdAt": "…", "startedAt": "…", "completedAt": "…",
  "creation": { "id": "…", "outputCdnId": "…", "outputWidth": 832, "outputHeight": 1216, "mediaKind": "image", "downloadUrl": "/cdn/file/…", "…": "…" }
}
```

`startedAt` appears once a worker picked the job up (absent while it waits). `creation` (server 2.15.7+) is exactly the
`creation` object of `GET /v1/creations/:id`, sent only when the job is `completed` and its creation is still yours
(trashed included, deleted not) — no second request needed.

`error` carries the failure reason on failed rows; `videoModel` / `imageModel`
name the channel the job was submitted on, `videoEngine` / `imageEngine` the engine that renders it (the creation
carries the same). `404 QUEUE_ITEM_NOT_FOUND`
if the id is unknown **or** belongs to someone else.

Settled rows past your newest ~200 are eventually moved to an archive
(never deleted); this endpoint reads the archive transparently, so a stored
`queueId` keeps resolving with its terminal status and `creationId`.

A failed poll (a network error, an empty `429` from the IP throttle, a `5xx`, `503 AUTH_UNAVAILABLE`) says nothing
about the job: it keeps running and stays charged. Keep the `queueId` and poll again later — never submit the same
job again. The SDK does this for you until its wait deadline.

### `GET /v1/queue?ids=a,b,c` — scope `read`

Up to 50 jobs in one request (server 2.15.7+): a comma list (or the parameter repeated), blanks dropped, duplicates
counted once.

```json
{ "items": [ { "queueId": "…", "status": "completed", "creation": { "…": "…" } }, { "queueId": "…", "status": "processing" } ],
  "missing": [ "…" ] }
```

`items` are the `GET /v1/queue/:queueId` bodies, in the order asked; `missing` lists the ids that are unknown or not
yours. `400 QUEUE_IDS_REQUIRED` (no id), `400 { "error": "TOO_MANY_QUEUE_IDS", "max": 50, "got": … }`,
`400 { "error": "INVALID_QUEUE_ID", "queueId": "…" }`; `503 DB_UNAVAILABLE` when the rows cannot be read right now
(never reported as `missing`): poll again.

### `POST /v1/queue/:queueId/cancel` — scope `generate`

Stop a generation that is still **pending** — the charge is refunded and the
queue slot released:

```json
{ "queueId": "…", "status": "cancelled" }
```

Once a worker has picked the job up there is no abort hook:
`409 { "error": "NOT_PENDING", "status": "processing" }` with the current
status. The race is benign — either you cancelled in time and were refunded,
or the generation completes and you keep it. `400 INVALID_QUEUE_ID` for a malformed id,
`404 QUEUE_ITEM_NOT_FOUND` for an unknown one, `403 NOT_OWNER` when the item isn't yours.

---

## Creations

### `GET /v1/creations` — scope `read`

The full listing engine — the same lenses and filters the studio's cloud
drive uses. `POST /v1/creations` mirrors it exactly with the params in a JSON
body, for when you'd rather keep search text out of URLs and proxy logs.

**Modes** — pick at most one; combining two is a
`400 { "error": "CONFLICTING_FILTERS" }`:

| Param | Values | Lens |
|---|---|---|
| *(none)* | `folderId` (`__root__` = ungrouped) · `trashed` (`1`/`true`/`yes`) | the default flat listing |
| `activity` | `all` \| `history` \| `uploaded` \| `likes` \| `public` \| `trash` \| `sdk` \| `mcp` \| `tg` \| `portfolio` \| `communityuploads` \| `communitycreations` | the studio's fixed collections (`tg` = made through the official Telegram bot; `community*` = what your community bot's members uploaded / generated with your key); anything else `400 UNKNOWN_ACTIVITY` |
| `smart` | `faces` \| `videos` \| `crop` \| `alpha` \| `favorites` | smart collections (`favorites` = creations inside starred folders) |
| `sharedFolderId` | a folder id | a folder shared **with** you (view access) |
| `groupId` | a folder-group id | every folder filed in that group, one listing (your own groups — see `GET /v1/folder-groups`); `404 GROUP_NOT_FOUND` / `403 NOT_AUTHORIZED` |

**Cross-cutting params** — compose with any mode:

| Param | Notes |
|---|---|
| `search` | whole-word AND over descriptions + tags; a trailing `*` makes a token a prefix (`cur*`); ≤ 128 chars / 8 tokens |
| `sort` | `newest` (default) \| `oldest` \| `updated` \| `size-desc` \| `size-asc` \| `type-asc` \| `type-desc` |
| `ratioFilter` | `square` \| `landscape` \| `portrait`, or a comma set (`square,portrait`); unknown ids are dropped |
| `from` / `to` | date range — ISO string or epoch ms |
| `hideFiled` | `1` — exclude creations already filed into a folder (history/uploaded/likes/sdk/mcp/tg lenses only) |
| `usedRef` | a creation id — only creations BUILT FROM it: any reference slot or lineage parent counts, clone families expanded; `400 INVALID_USED_REF` on a malformed id |
| `likeFilter` | `liked` \| `unliked` — keep the creations the key owner liked / did not like; any mode, shared folders included (always your own likes); on `activity=likes`, `unliked` returns nothing. Empty or `all` = no filter; anything else `400 INVALID_LIKE_FILTER` (body `allowed`) |
| `mediaKind` | `image` (GIFs included) \| `video` (clips: mp4/webm/mov or anything with a duration) \| `audio` (MP3 uploads). Empty or `all` = no filter; anything else `400 INVALID_MEDIA_KIND` (body `allowed`) |
| `blockNSFW` | `1` — exclude NSFW rows on this call, even when the account shows them (your account-level preference applies regardless) |
| `random` | `1` — return `{ "creation": Row \| null }` instead of a page: ONE uniformly-sampled creation from the whole filtered collection, images and videos only. Not available on the trash nor with `mediaKind=audio` (`400 RANDOM_NOT_SUPPORTED`; the latter carries `mediaKind: "audio"`) |
| `limit` / `page` / `beforeDate` | `limit` 1..100 default 20 · `page` 1-based · `beforeDate` cursor |

```json
{
  "creations": [{
    "creationId": "…", "prompt": "…", "description": "…",
    "toolKind": "image-gen", "style": "…", "quality": "high", "aiModel": "gen8.3", "imageEngine": "gen8",
    "outputCdnId": "…", "downloadUrl": "/cdn/file/…",
    "width": 2048, "height": 2048,
    "mediaKind": "image", "hasAudio": false,
    "isUploaded": false, "source": "sdk", "creationDate": "…",
    "folderId": "…", "inTrash": false, "isPublicShared": false,
    "likes": 3, "isLiked": true, "isOwner": true,
    "nsfwFlagged": false, "nsfwRate": 0.1, "username": "…"
  }],
  "page": 1, "limit": 20, "count": 20,
  "nextBeforeDate": "…"
}
```

Generated rows carry the engine that rendered them (`videoEngine` / `imageEngine`, e.g. `"gen8"`) and the versioned
model (`aiModel: "gen8.3"`; older rows `"gen7.2"`, `"gen8.0"`, `"gen8.1"` or `"gen8.2"`; wallpaper-resize rows, new ones included, carry
those of the wallpaper engine). `videoModel` / `imageModel` only name the channel the
row was submitted on — rows from the `next` channel before the switch carry `"next"` — so classify history by
engine, not by channel.

`count` is the rows in **this** page, not the collection total.
`nextBeforeDate` is present only while a further page may exist **and** the
rows are in newest-first date order (the default `sort`, no relevance-ranked
search) — feed it back as `beforeDate`; for any other ordering, page with
`page`. `prompt`, `nsfwRate` and `folderId` are owner-only; `likes` is the
total count and `isLiked` is whether *your* account liked the row. `source`
is `web` (studio), `sdk`, `mcp`, `api` or `bot` (the official Telegram bot); rows imported from the older 2DAI
apps carry `legacy` or `gen6`.

### `GET /v1/feed` — scope `read`

The cross-user public feed, newest-published first. Query: `limit` (1..48,
default 24) · `page` (1-based, ≤ 1000) · `includeNsfw` (`1` to include
flagged rows).

```json
{ "creations": [ … ], "page": 1, "limit": 24, "hasMore": true }
```

Rows are the same shape as above; rows you don't own hide their prompts.

### `GET /v1/creations/:id` — scope `read`

Returns `{ "creation": { … } }` — the full owner view: prompts, dimensions,
references, NSFW rating, lineage, folder, timestamps, plus `downloadUrl`.
Note the key is `creation.id` here, not `creationId`.
`404 CREATION_NOT_FOUND` when unknown, not yours, or deleted.

### Organising — scope `manage`

| Endpoint | Body | Returns |
|---|---|---|
| `POST /v1/creations/:id/move` | `{ folderId }` — `null`/`root`/`__root__` detaches | `{ creationId, folderId, previousFolderId }` (`previousFolderId`: where it was, `null` at the root — to undo) |
| `POST /v1/creations/:id/trash` | — | `{ creationId, trashed: true }` |
| `POST /v1/creations/:id/restore` | — | `{ creationId, trashed: false }` |
| `DELETE /v1/creations/:id` | — | `{ creationId, deleted: true }` |
| `POST /v1/creations/:id/clone` | — | `{ creation }` (full owner view of the copy) |

Permanent delete requires the creation to be **in trash first**, else
`409 NOT_IN_TRASH`. Other codes: `404 CREATION_NOT_FOUND`, `403 NOT_AUTHORIZED`,
`410 ALREADY_DELETED`, `403 INVALID_FOLDER`.

Clone makes a byte-identical duplicate (images only) with its own CDN file,
inheriting the original's description/tags/moderation verdict; no credit
cost, but the upload tier + storage-quota gates apply. Clone-specific codes:
`403 CLONE_FORBIDDEN`, `400 CLONE_UNSUPPORTED_MEDIA` (video/gif),
`409 CREATION_HAS_NO_MEDIA`, `403 UPLOAD_NOT_ALLOWED_FOR_TIER`,
`413 STORAGE_QUOTA_EXCEEDED`.

### Likes, bulk actions, reorder — scope `manage`

| Endpoint | Body | Returns |
|---|---|---|
| `POST /v1/creations/:id/like` | `{ "liked": true \| false }` | `{ liked, likeCount, changed }` |
| `POST /v1/creations/reorder` | `{ "creationIds": [ … ] }` (≤ 1000) | `{ reordered }` |
| `POST /v1/creations/batch` | `{ "action": "trash" \| "untrash" \| "delete", "ids": [ … ] }` (≤ 1000) | `{ action, requested, processed, skipped }` |

`like` is an idempotent **SET**, not a toggle — retries are safe, and
`changed: false` means the state already matched. Any live creation is
likeable; trashed/deleted rows answer `410`. `reorder` stamps
`creationIds[i]` with sort index `i` (ids you don't own are silently
skipped). `batch` is owner-only; rows whose state doesn't fit the action are
counted in `skipped` — `delete` requires rows already in trash.

### NSFW + reference tooling

| Endpoint | Scope | Returns |
|---|---|---|
| `POST /v1/creations/:id/flag-nsfw` | `manage` | `{ nsfwFlagged: true, nsfwManual: "nsfw", nsfwRate }` |
| `POST /v1/creations/:id/explain-nsfw` | `generate` | `{ explanation, cached, nsfwRate, nsfwThreshold }` |
| `POST /v1/creations/:id/score-face-ref` | `generate` | `{ score, scoredAt, cached }` |
| `POST /v1/creations/:id/score-character-ref` | `generate` | `{ score, scoredAt, cached }` |

All four are owner-only. `flag-nsfw` is a manual safe → NSFW escalation (the
reverse direction isn't exposed here) and flips the CDN gate immediately.
The other three are **cached on the row**: the first call burns a vision-LLM
pass (hence the `generate` scope), repeats answer from the stored result with
`cached: true`. Codes: `400 NOT_FLAGGED` (explain on a clean row),
`422 SCORE_PARSE_FAILED`, `503` = the LLM pass didn't land — retry later.

### Publishing — scope `publish`

| Endpoint | Returns |
|---|---|
| `POST /v1/creations/:id/publish` | `{ creationId, isPublicShared: true }` |
| `POST /v1/creations/:id/unpublish` | `{ creationId, isPublicShared: false }` |

`409 CREATION_IN_TRASH` — restore it first.
`409 UPLOADED_NOT_PUBLISHABLE` — uploaded source files can't be published, only
your own generations.
`409 NSFW_NOT_PUBLISHABLE` — an NSFW creation can't be public.
`409 CLONE_NOT_PUBLISHABLE` (server 2.15.7+) — « A copy of a creation that is not yours cannot be made public. »

---

## Uploads

### `POST /v1/uploads` — scope `generate`

`multipart/form-data` with a single file field named **`file`**, plus optional
text fields:

| Field | Meaning |
|---|---|
| `targetFolderId` | file the upload straight into this folder (instead of the drive root). Must be a folder you can write to — yours, or shared with you with editor rights; system folders excluded. Otherwise `403 INVALID_FOLDER` and the upload is discarded. The duplicate check below is scoped to this folder |
| `croppedFromCreationId` | record the upload as a **crop** of a creation you own (images only) |
| `erasedFromCreationId` | record the upload as an **erase** edit — mutually exclusive with `croppedFromCreationId` |

```bash
curl -X POST https://api.2dai.io/v1/uploads \
  -H "Authorization: Bearer $TWODAI_API_KEY" \
  -F "file=@./ref.jpg" \
  -F "targetFolderId=$FOLDER_ID"
```

Uploads open at **Explorer** (`403 UPLOAD_NOT_ALLOWED_FOR_TIER` below). Accepted types: JPEG, PNG, WebP, GIF, MP4 /
M4V (from Holder, `403 VIDEOS_NOT_ALLOWED` below), and MP3 — the audio reference of a clip: 5 minutes max, from
Explorer (like video), no vision caption (the file name and length label it); the row comes back with
`mediaKind: "audio"` and `duration` in seconds.

The file size cap follows the tier (`413 FILE_TOO_LARGE` above it, with `maxBytes`):

| Tier | Max file size |
|---|---|
| Explorer | 10 MB |
| Holder | 25 MB |
| Believer / Supporter | 50 MB |
| Founder | 100 MB |

Returns the created creation object directly (not wrapped).

Notable errors: `400 NO_FILE`, `400 INVALID_MIME`, `403 UPLOAD_NOT_ALLOWED_FOR_TIER`,
`403 VIDEOS_NOT_ALLOWED`, `403 AUDIO_NOT_ALLOWED`, `400 AUDIO_TOO_LONG { maxSeconds }`,
`403 NSFW_REJECTED { nsfwRate, message, category?, termsUrl }`, `403 INVALID_FOLDER`,
`413 FILE_TOO_LARGE`, `413 STORAGE_QUOTA_EXCEEDED`, `409 DUPLICATE_IN_FOLDER`
(identical bytes already in that folder), `400 INVALID_MEDIA` (a file the platform cannot read), `400 PROTECTED_MEDIA`
(a DRM-protected video), `429 UPLOAD_IN_PROGRESS` (too many uploads at once on the account, `max`),
`503 UPLOAD_BUSY` (the server's upload buffer is full: retry after `retryAfterS`, also sent as `Retry-After`),
`503 CDN_UNAVAILABLE` (the storage service is briefly unreachable and nothing was stored: retry after `retryAfterS`,
also sent as `Retry-After`).

### `GET /v1/uploads/check-duplicate` — scope `read`

Advisory pre-flight dedup: does a creation with this content hash already
exist? Query: `md5` (32 hex chars — the md5 of the file bytes) · `folderId`
(optional; omit to check the drive root).

```json
{ "duplicate": true, "existingCreationId": "…", "folderId": "…" }
```

Saves the full upload round-trip, but the upload itself still re-checks — a
concurrent upload can race a `false`, so treat it as a hint, not a lock.

---

## Folders

| Endpoint | Scope | Body / query | Returns |
|---|---|---|---|
| `GET /v1/folders` | `read` | `limit` (default 20, max 100) · `beforeDate` (cursor) · `sort` | `{ folders: [...], nextBeforeDate }` |
| `POST /v1/folders` | `manage` | `{ title, description?, groupId? }` — title ≤ 40, description ≤ 500; `groupId` must be one of your groups | `{ folder }` |
| `PATCH /v1/folders/:id` | `manage` | `{ title?, description?, groupId?, posterCreationId?, isFavorite? }` — at least one. `groupId`: string sets the group, `null` detaches. `posterCreationId`: string pins the poster, `null` clears. `isFavorite`: boolean | `{ folder }` |
| `DELETE /v1/folders/:id` | `manage` | `?trashContents=1` also trashes the contents | `{ folderId, deleted: true }` |

An account holds up to **500 folders** — `409 FOLDER_LIMIT_REACHED` past the
cap. Folder shape:

```json
{ "folderId": "…", "title": "…", "description": "…", "icon": "…",
  "kind": "private", "isPublicShared": false, "isShared": false,
  "posterCreationId": "…", "groupId": "…", "isFavorite": false,
  "createdAt": "…", "updatedAt": "…" }
```

`groupId` is absent when the folder is ungrouped; `isFavorite` marks the
sidebar star (starred folders feed the `smart=favorites` lens).

The list is newest-first by `createdAt` by default, and `nextBeforeDate` is
present only when a further page may exist — feed it back as `beforeDate`, same
as `GET /v1/creations`.

`sort` accepts the same vocabulary as the dashboard: `index`, `date-desc`,
`date-asc`, `name-asc`, `name-desc`, `update-desc`. Note the interaction with the
cursor: `beforeDate` filters on the creation date, so it can only page a
date-descending sequence without skipping or repeating rows. Ask for
`name-asc` (or any non-date order) and you get your ordering, but
**`nextBeforeDate` is omitted** — raise `limit` instead, which at 100 covers any
realistic number of collections. The alternative, accepting `sort` and handing
back a cursor that silently corrupts the sequence, would be the worse contract.

Errors: `400 INVALID_TITLE` (with `maxLength`), `400 NO_UPDATES`,
`400 FIXED_KIND_PROTECTED` (system folders can't be renamed or deleted),
`404 NOT_FOUND`, `403 NOT_AUTHORIZED`.

### Folder groups

Groups are the collapsible sections the studio's cloud-drive sidebar
organises collections into. They hold folders, never creations directly:

| Endpoint | Scope | Body | Returns |
|---|---|---|---|
| `GET /v1/folder-groups` | `read` | `sort` | `{ groups: [...] }` — sidebar order (`index`) by default |
| `POST /v1/folder-groups` | `manage` | `{ title, color? }` | `{ group }` |
| `PATCH /v1/folder-groups/:id` | `manage` | `{ title?, color? }` — at least one | `{ group }` |
| `DELETE /v1/folder-groups/:id` | `manage` | — | `{ groupId, deleted: true }` |

Group shape: `{ groupId, title, sortIndex, collapsed, color?, createdAt, updatedAt }`. `color` (server 2.15.7+) is
one of `violet`, `indigo`, `blue`, `sky`, `teal`, `green`, `amber`, `orange`, `pink`, `red` (anything else: `400
INVALID_COLOR`), absent when the group has none; a group created without one takes the next colour of the rotation.
`sort`: `index` (the drag order, then title), `date-desc`, `date-asc`, `name-asc`, `name-desc`, `update-desc`; any
other value is `index`.
An account holds up to **100 groups** (`409 GROUP_LIMIT_REACHED`). Deleting a
group only **detaches** its member folders back to the ungrouped pane —
folders and creations are never deleted through this route. Move folders in
and out via `PATCH /v1/folders/:id` with `groupId`.

---

## Stats

Read-only account analytics, all scope `read`. `overview` and `top` are
served from a server-side cache; their `cache` block
(`{ computedAt, ageSeconds, stale }`) says how fresh the numbers are —
`stale: true` means a background refresh was kicked, re-fetch shortly.

### `GET /v1/stats/overview`

```json
{
  "storage": { "usedBytes": 0, "quotaBytes": 0, "imageBytes": 0,
               "videoBytes": 0, "uploadBytes": 0, "conversationBytes": 0,
               "trashBytes": 0 },
  "counters": { "totalCreations": 0, "weekCreations": 0, "weekDelta": 0,
                "privateFolders": 0, "sharedFolders": 0,
                "favoriteFolders": 0, "trashCreations": 0 },
  "streak": { "days": 0 },
  "smartSummaries": [{ "id": "faces", "count": 0 }],
  "toolsRecent": { "image-gen": { "total": 0, "recentIds": ["…"] } },
  "cache": { "computedAt": "…", "ageSeconds": 12, "stale": false }
}
```

`conversationBytes` is the size of your TIXI conversations, counted in `usedBytes`.

### `GET /v1/stats/generations?days=30|90`

Generation volume + spend over the window (any other `days` is a 400); a live
aggregate memoized ~60 s per window:

```json
{
  "days": 30,
  "totals": { "count": 0, "costUsd": 0 },
  "byDay": [{ "day": "2026-08-01", "count": 0, "costUsd": 0 }],
  "byTool": [{ "toolKind": "image-gen", "count": 0, "costUsd": 0 }],
  "bySource": { "machine": { "count": 0, "costUsd": 0 },
                "studio":  { "count": 0, "costUsd": 0 } }
}
```

`machine` is work made through keys (SDK / MCP / raw REST); `studio` is the
web app.

### `GET /v1/stats/top`

Most-used references (with the config the studio would suggest for each),
styles and keywords:

```json
{
  "topRefs": [{ "referenceCreationId": "…", "useCount": 0,
                "suggestedTool": "character-ref", "latestUsedAt": "…",
                "suggestedConfig": { "quality": "high", "style": null,
                                     "motionStyle": null, "requestedDuration": null,
                                     "isEnhanced": false, "frameInterpolation": false } }],
  "topStyles": [{ "style": "…", "count": 0 }],
  "topKeywords": [{ "tag": "…", "count": 0 }],
  "cache": { "computedAt": "…", "ageSeconds": 12, "stale": false }
}
```

---

## Wallet & tiers (read-only)

The money family is **read-only by construction**: no deposit, withdraw, swap
or lock operation exists anywhere on the API-key surface — those live in the
dashboard. The wallet reads require the opt-in `finance` scope (never in the
mint defaults); the two catalogue reads only need `read`.

### Scope `read`

| Endpoint | Returns |
|---|---|
| `GET /v1/tiers` | `{ tiers: [{ key, name, valueUSD, icon?, color?, settings? }, …] }` — the public tier catalogue |
| `GET /v1/token/price` | `{ usdPrice, asOf, staleMs }` — the cached $2DAI quote (machine calls never trigger a live refresh). `503 PRICE_UNAVAILABLE` when no cache exists yet |

### Scope `finance`

| Endpoint | Query | Returns |
|---|---|---|
| `GET /v1/wallet` | — | `{ tokens, creditUsd, tier, pendingWithdrawal, pendingSwap, lockActive }` |
| `GET /v1/account/tier` | — | `{ effective, legs: { db, watermark, holdWatermark, dynamic } }` — the effective tier is the max of the 4 legs |
| `GET /v1/wallet/lock` | — | `{ kind: "none" }`, or `{ kind: "active" \| "expiring-soon", lock, remainingMs }` |
| `GET /v1/wallet/transactions` | `limit` (5..50, default 20) · `page` (**0-based**) | `{ transactions: [{ id, type, status, asset, amount, hash, date, processedDate, counterparty, reason, needsAdminReview, secondaryUsd }], page, pageSize, hasMore }` |
| `GET /v1/wallet/balance-history` | `limit` = days (7..365, default 90) | `{ currentBalance, airdropUsdCredit, points: [{ date, balance, delta, type }] }` |
| `GET /v1/wallet/credit-history` | `limit` = days (7..365, default 90) | `{ currentCredit, tokenBalance, points: [{ date, balance, delta, type }] }` |
| `GET /v1/wallet/credit/sources` | `days` (1..365, default 30) | `{ days, accruedUsd, bonusesUsd, swappedUsd, spentUsd }` |

`amount` is a magnitude — the direction comes from `type`. `secondaryUsd` is
set on swap rows only. A key without the scope gets
`403 { "error": "MISSING_SCOPE", "requiredScope": "finance", "requiredScopes": ["finance"], "scopes": [ … ] }`. A bot,
community or partner key (a key with a policy) gets `403 KEY_POLICY_FORBIDDEN` on these 7 routes, with or without
`finance` (the policy is checked first since server 2.15.7).

---

## TIXI chats and Studio

Two opt-in scope areas, `chats` and `studio`, each used with a verb. The routes, query parameters, shapes and error
codes are on their own pages:

- **[TIXI chats](TIXI-Chats#rest)** — `GET /v1/chats`, `GET /v1/chats/:chatId`, `PATCH` / `move` / `trash` /
  `restore` / `DELETE`, `/v1/chats/trash/restore|purge|empty`, `/v1/chats/folders*`. Read and organise only.
- **[Studio](Studio#rest)** — `/v1/studio/workflows*` (list, summary, organise, quote, run), `/v1/studio/runs*`
  (get, list, cancel, resume), `/v1/studio/tasks*`, `/v1/studio/folders*`. Never edits a workflow graph.

Conventions on these routes: `chatFolderId` / `workflowFolderId` name the chat and Studio folders (`folderId` stays
a Cloud collection), `"none"` (or `null` in a body) means no folder, every date is ISO-8601, and the Terms of Use
never block a key.

---

## Downloading

### `GET /cdn/file/:cdnId` — scope `read`

Send the same bearer; the response is the raw bytes (not JSON), with
`content-type`, `content-length` and `etag` passed through.

```bash
curl -L "https://api.2dai.io/cdn/file/<outputCdnId>" \
  -H "Authorization: Bearer $TWODAI_API_KEY" -o out.jpg
```

You can append an extension (`/cdn/file/<id>.jpg`) and pass CDN transform
params: `?s=<px>` scales the longest edge keeping the aspect ratio (what you
want for previews), `?w=<px>` / `?h=<px>` target one axis and may crop. `?s`
takes precedence over `?w` / `?h` when both are sent. `?watermark=1` overlays the 2DAI watermark,
bottom right (images and every frame of a video; an audio file is served as is).

```bash
curl -L "https://api.2dai.io/cdn/file/<id>?s=512" \
  -H "Authorization: Bearer $TWODAI_API_KEY" -o preview.jpg
```

Publicly-shared creations serve without auth; everything else requires the key
that owns them. `404` for unknown ids, `403` when the key may not see that file. Two `503`s are transient — wait the
`Retry-After` delay and retry:

- the file store is busy: `Retry-After` about 30 s, body `{"error":"Memory budget reached, retry shortly"}` (the
  SDK reports it as `MEMORY_BUSY`);
- the watermark could not be applied this time: `Retry-After: 10`, `Cache-Control: no-store`, body
  `{"error":"Video watermark failed, retry shortly","details":{"retryAfterS":10}}` on a video, `"Image watermark
  failed, retry shortly"` on an image or a frame (the SDK reports both as `WATERMARK_BUSY`, from 3.8.3). The
  unwatermarked file is never sent in its place.

---

## Limits worth knowing

- **Pending generations** are capped per tier (1 for a Guest, 4 for an Explorer) —
  `409 QUEUE_LIMIT_REACHED` when you exceed it. Poll and retry.
- **Pagination** — `limit` maxes out at 100 (48 on the feed; 50 on wallet
  transactions).
- **References** are capped per tool (strict `400 TOO_MANY_REFS` — see the
  caps table above).
- **Bulk** — `reorder` and `batch` take at most 1000 ids per call.
- **Drive** — 500 folders and 100 folder groups per account
  (`409 FOLDER_LIMIT_REACHED` / `GROUP_LIMIT_REACHED`).
- **JSON bodies** are capped at 5 MB; prompts at the account's `promptMaxChars` (`GET /v1/me`; tier ladder 1,500 → 20,000).
- **Idempotency** — submits carry a `clientToken` (`/v1/generate/similar` too since server 2.15.7). Re-sending an
  identical call within a few seconds returns `409 IDEMPOTENT_RETRY` instead of charging twice, with the first job's
  `queueId` when it is yours.
  Pass your own token to control the window. Without a valid token the server
  derives one from the call itself (prompt, settings, source and reference ids,
  audio reference, 5 s bucket), so two submits that differ by a reference are
  never mistaken for a retry.
- **Rate/abuse** — repeated auth failures and 404s count against your IP; a
  blocked IP gets `429` with an empty body and no `Retry-After` on every route, for a fixed time (from 15 minutes)
  whatever it sends meanwhile. Jobs already queued are not affected: keep their `queueId` and read them later.
  There is no per-key request-count limit today.
