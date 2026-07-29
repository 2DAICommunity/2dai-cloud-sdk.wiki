# 2dai-cloud-sdk

Typed JavaScript/TypeScript client for the [2DAI](https://2dai.io) generation
API. Generate images and video, upload references, organise your cloud drive,
and download results — all with an API key. Node 18+ and modern browsers, zero
runtime dependencies.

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
| Generate | `client.generate` | `image`, `imageWithRefs`, `video` — auto-polls to completion |
| Upload | `client.uploads` | bring your own image/gif/mp4 as a reference |
| Cloud drive | `client.folders`, `client.creations` | folders, move, trash/restore, delete, publish/unpublish |
| Download | `client.cdn` | authenticated bytes / file / Blob / data-URL |
| Account | `client.me()` | credit, tier, key scopes & spend |

## Pages

- **[Getting Started](Getting-Started)** — install, get a key, first generation, config
- **[Generating](Generating)** — images, aspect ratios, references, video, the queue
- **[Uploads](Uploads)** — push local media into your library
- **[Cloud Drive](Cloud-Drive)** — folders + organising creations
- **[Downloading](Downloading)** — the CDN wrapper
- **[Keys & Scopes](Keys-and-Scopes)** — scope matrix, spend caps, key hygiene
- **[Error Handling](Errors)** — typed errors you can branch on
- **[Troubleshooting](Troubleshooting)** — client-side codes, browser notes, retries & pagination
- **[Recipes](Recipes)** — end-to-end patterns
- **[API Reference](API-Reference)** — every method and type
- **[REST API](REST-API)** — the raw HTTP contract, for any language

## Key facts

- **Async generation.** Every generation goes through a queue. `generate.*`
  polls to completion by default and returns the finished creation; pass
  `{ wait: false }` for the ticket.
- **Credit.** API generations spend your account's USD credit exactly like the
  studio. A key can carry an optional spend cap.
- **Scopes.** Keys are scoped: `read`, `generate`, `manage`, `publish`. The SDK
  surfaces a `ScopeError` if a call needs a scope your key lacks.
- **Not on JavaScript?** Everything here is plain HTTP — see the
  **[REST API](REST-API)** page for endpoints, payloads and curl examples.
