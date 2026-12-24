# 2dai-cloud-sdk

Typed JavaScript/TypeScript client for the [2DAI](https://2dai.io) generation
API. Generate images (up to 6 references, legible text) and video **with sound** — upload references, organise your cloud drive,
and download results — all with an API key. Node 22+, server side (call it from your backend, never from a
browser), zero runtime dependencies.

```bash
npm install 2dai-cloud-sdk
```

```ts
import { Client } from '2dai-cloud-sdk';

const client = new Client({ apiKey: process.env.TWODAI_API_KEY! });

const gen = await client.generate.image({ prompt: 'a red origami fox', aspectRatio: '1:1' });
await client.download(gen, { savePath: './fox' }); // → ./fox.jpg
```

## What you can do

| Area | Namespace | Highlights |
|---|---|---|
| Generate | `client.generate` | `image` (up to 6 references), `imageWithRefs` (incl. smart edit), `artisticStyle`, `wallpaper`, `video` (with sound, first frame + 6 references, audio reference), `similar` — auto-polls to completion |
| Artistic styles | `client.artisticStyles` | the curated styles behind `generate.artisticStyle` |
| Upload | `client.uploads` | bring your own image/gif/mp4/m4v, file it into a folder, md5 dedup pre-flight |
| Cloud drive | `client.folders`, `client.creations` | lenses + search, folders & groups, likes, bulk actions, trash/restore, publish, the public feed |
| Download | `client.cdn` | authenticated bytes / file / Blob / data-URL |
| Stats | `client.stats` | storage, streak, volume + spend, most-used refs |
| Wallet (read-only) | `client.finance` | balance, tier, transactions — opt-in `finance` scope |
| TIXI chats | `client.chats` | list, search, read and organise your TIXI conversations — opt-in `chats` scope |
| Studio | `client.studio` | quote, run and schedule your workflows, follow runs — opt-in `studio` scope |
| Account | `client.me()` | credit, tier, key scopes & spend, the engine per channel, the presets and lengths open to the tier, the 2DAI links (`links`) |

## Pages

- **[Getting Started](Getting-Started)** — install, get a key, first generation, config
- **[Generating](Generating)** — images, references, smart edit, artistic styles, wallpaper, video with sound, the queue
- **[Uploads](Uploads)** — push local media into your library, filing + dedup
- **[Cloud Drive](Cloud-Drive)** — lenses, search, folders & groups, likes, bulk actions, the feed
- **[Downloading](Downloading)** — the CDN wrapper
- **[Stats & Wallet](Stats-and-Wallet)** — account analytics + read-only wallet data
- **[TIXI chats](TIXI-Chats)** — read and organise your TIXI conversations
- **[Studio](Studio)** — workflows, runs, tasks, Studio folders
- **[About the Models](About-the-Models)** — the engine per channel (`me().modelLabels`), the `next` channels, 2DAI❤️ART, private cloud
- **[Keys & Scopes](Keys-and-Scopes)** — scope matrix, spend caps, key hygiene
- **[Error Handling](Errors)** — typed errors you can branch on
- **[Troubleshooting](Troubleshooting)** — client-side codes, server side vs browser, retries & pagination
- **[Recipes](Recipes)** — end-to-end patterns
- **[API Reference](API-Reference)** — every method and type
- **[REST API](REST-API)** — the raw HTTP contract, for any language

## Key facts

- **Engines per channel.** `generate.image` and `generate.video` run the Gen8 engines on their default
  channel; `me().modelLabels` names them (today Gen8.2). Images keep up to 6 references natively, with legible
  text and long literal prompts; clips come **with sound**, from a first frame plus up to 6 references, with an
  optional ratio and audio reference.
- **Presets and lengths follow the tier.** The presets are `fast`, `normal`, `high`, `max`, `ultra` and
  `ultimate`, the same ids for images and video (`max`, `ultra` and `ultimate` finish with a model upscale).
  `me().qualities` lists the presets open to the account, `me().videoDurations` the lengths in exact seconds (1, 5,
  8, 10, 12, 15, 17, 20, opened by tier). Video opens at Explorer. See [Generating](Generating#presets).
- **`next` is kept for the next engine.** The next channel closed on 2026-11-11: it answers 400
  `VIDEO_MODEL_UNAVAILABLE` / `IMAGE_MODEL_UNAVAILABLE`, uncharged, until an engine opens it (see
  `me().modelChannels`). Leave `videoModel` / `imageModel` unset.
- **Async generation.** Every generation goes through a queue. `generate.*`
  polls to completion by default and returns the finished creation; pass
  `{ wait: false }` for the ticket. A paid job is never lost: once a submit is accepted every error carries its
  `queueId` — collect it with `queue.waitFor`, never submit it again (see [Errors](Errors#a-paid-job-is-never-lost)).
- **Credit.** API generations spend your account's USD credit exactly like the
  studio. A key can carry an optional spend cap.
- **Scopes.** Keys are scoped: `read`, `generate`, `manage`, `publish`, plus
  the opt-in areas `finance` (read-only wallet), `chats` (TIXI conversations)
  and `studio` (workflows). The SDK surfaces a `ScopeError` if a call needs a
  scope your key lacks.
- **Not on JavaScript?** Everything here is plain HTTP — see the
  **[REST API](REST-API)** page for endpoints, payloads and curl examples.
- **Proprietary stack on 2DAI's private cloud** — same weights the
  studio uses, not resold third-party access. See
  **[About the Models](About-the-Models)**.

## Links

- **Website** — [www.2dai.io](https://www.2dai.io)
- **Terms of Use** — [www.2dai.io/terms](https://www.2dai.io/terms) · **Privacy policy** — [www.2dai.io/privacy](https://www.2dai.io/privacy)
- **Telegram** — [t.me/Token2dAI](https://t.me/Token2dAI) · chat, the free /gen bot, support
- **X** — [@2DAICommunity](https://x.com/2DAICommunity) · news, launches, drops
- **Instagram** — [@2dai.io](https://www.instagram.com/2dai.io/) · art and series
- **YouTube** — [@2DAICommunity](https://www.youtube.com/@2DAICommunity) · videos and sagas
- **Reddit** — [r/2DAI](https://www.reddit.com/r/2DAI/)
- **TikTok** — [@2daicommunity](https://www.tiktok.com/@2daicommunity) · short clips

The API sends the same links in `me().links` (SDK ≥ 3.5.0), every URL absolute, so an app shows them without
hard-coding them:

```ts
const { links } = await client.me();
console.log(links?.terms, links?.privacy, links?.website);
for (const s of links?.socials ?? []) console.log(s.name, s.url); // Telegram, X, Instagram, YouTube, Reddit, TikTok
```

A moderation refusal carries the Terms link too: see [Moderation refusals](Errors#moderation-refusals).
