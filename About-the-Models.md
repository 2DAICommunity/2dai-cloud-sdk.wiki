# About the models

> 2DAI runs its own models, and unlike others, we don't resell model access.
> All our models originate from the open-source community or our own R&D — we
> then disassemble, modify, fine-tune and optimize them to align with our
> legacy and **2DAI❤️ART** lines. They also run on our own private cloud
> network.

> **The engine behind each channel** is reported by the API, never hard-coded:
> `me().modelChannels` gives the engine id per channel (`'gen8'`) and
> `me().modelLabels` its display names (`{ engine: 'gen8', family: 'Gen8', label: 'Gen8.3' }`), and
> `me().channels` (server 2.9.0, SDK ≥ 3.4.0) what that engine takes: reference cap, sound, aspect ratio,
> frame rate, presets and lengths with the account's access resolved.
> Today both default channels (`generate.image`, `generate.video`) run **Gen8.3**:
> images with up to 6 references kept natively, legible text and long literal
> prompts; video **with sound**, from a first frame plus up to 6 references,
> an optional ratio and an optional audio reference. Wallpaper resize keeps its
> own engine.

> **The `next` channels** (`videoModel: 'next'`, `imageModel: 'next'`) are kept
> for the next engine. They closed on 2026-11-11: they answer 400
> `VIDEO_MODEL_UNAVAILABLE` / `IMAGE_MODEL_UNAVAILABLE`, uncharged, until an
> engine opens them (see `me().modelChannels`).

## What that means in practice

- **Same weights everywhere.** The images and videos this SDK produces come
  off the exact same stack as the ones you get from the 2DAI studio
  at [2dai.io](https://2dai.io) — no watered-down "developer tier", no
  throttled model.
- **In-house LLM rewriter.** Prompt enhancement (the "TIXI" pass that
  expands short prompts) runs on a proprietary rewriter we operate — not a
  re-sold third-party LLM.
- **Private cloud.** Both the image/video generator and the rewriter run on
  network infrastructure we own end-to-end. Your prompts and outputs never
  transit through a public multi-tenant model API.

## Where the model version shows up

The model version is stamped on every generated `Creation`, next to the engine that rendered it:

```ts
const gen = await client.generate.image({ prompt: 'a red origami fox' });
gen.aiModel;     // 'gen8.3'
gen.imageEngine; // 'gen8'
```

Classify history by `videoEngine` / `imageEngine` (or `aiModel`, and `hasAudio` for sound), never by channel:
`videoModel` / `imageModel` only say which channel the job was submitted on, and a channel can change engine.
New Gen8 rows carry `videoModel: 'default'`; rows rendered on the `next` channel before the switch carry
`videoModel: 'next'`; older rows keep `aiModel: 'gen7.2'`, `'gen8.0'`, `'gen8.1'` or `'gen8.2'`. Wallpaper-resize outputs, new ones
included, carry the `aiModel` and `imageEngine` of the wallpaper engine.

## Versioning

The model version bumps forward when we retrain — `Creation.aiModel` on the
returned record is always authoritative. The SDK follows its own semver
independently.

## The related MCP server

If you'd rather let an agent (Claude, Cursor, VS Code, Codex, Gemini CLI, Cline,
Devin Desktop — formerly Windsurf — or any other MCP app) drive
your 2DAI account instead of scripting the SDK yourself, the same stack is
exposed as an MCP server:
[`2dai-mcp-server`](https://github.com/2DAICommunity/2dai-mcp-server/wiki).
Same weights, same private cloud, same rules.
