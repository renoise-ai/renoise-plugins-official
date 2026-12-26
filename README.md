# renoise-plugins-official

AI video production skills by Renoise — creative direction, generation, analysis, and e-commerce content.

## Skills

| Skill | Description |
|-------|-------------|
| **Create with Renoise** (`renoise`, formerly `director`) | The place to start for any video, image or audio: picks the workflow and model, and builds exact text, logos and data in code |
| `model-routing` | Internal task-to-model router and per-modality prompting guides |
| `video-fission` | Portable controlled-variant experiments from one owner-authorized source video |
| `video-remake` | Portable reference-video recreation with controlled character, product, brand, prop, or scene replacement |
| `renoise-cli` | Native CLI for your own terminal, scripts, and CI, and the rn kit for local editing and checks (not a generation path in conversations) |
| **Setup / Account** (`renoise-setup`) | Connect the Renoise tools (browser sign-in), optional CLI install/update, and readiness checks |
| **Renoise Annotation Board** (`canvas`) | Local image/frame annotation board for snapshots and structured revision handoff |

## Installation

> **⚠️ Upgrading from an older build?** As of **1.0.0** the plugin is unified under the name **`renoise`** on every host. Older installs registered as **`video-maker`** (Codex/OpenClaw, and very early Claude Code builds) **do not auto-update** — see [Version & upgrading](#version--upgrading) for the one-time migration steps.

### Claude Code

1. Add the marketplace:

```bash
claude plugin marketplace add renoise-ai/renoise-plugins-official
```

2. Install the plugin:

```bash
claude plugin install renoise@renoise-plugins-official
```

3. Connect your Renoise account: run `/mcp`, choose `plugin:renoise:renoise`, and sign in in the browser. `/renoise:setup` walks through this and also sets up the Credits statusLine:

```
/renoise:setup
```

### Claude Desktop

In **Cowork**, open **Customize → Plugins → + → Add marketplace → Add from a repository**, enter `https://github.com/renoise-ai/renoise-plugins-official`, then install **renoise**. Cowork asks you to sign in to Renoise in the browser the first time the Renoise tools are used; no separate Terminal is required.

### OpenClaw

```bash
openclaw plugins install @renoise/plugin
```

### Codex / ChatGPT Desktop

Add the repository marketplace with the native Codex plugin command:

```bash
codex plugin marketplace add renoise-ai/renoise-plugins-official
```

Restart the ChatGPT desktop app, open **Plugins**, select the **Renoise** marketplace, and install **renoise**. Codex Desktop is available on macOS and Windows; on Linux, use the same plugin through Codex CLI.

### ChatGPT Directory package (maintainers)

`npm run build:openai` builds the ChatGPT / Codex Directory upload from this plugin's own `plugin.json` and `mcp.json`: it keeps the portable skills and the one remote MCP server (pointed at its ChatGPT entry, `https://renoise.ai/api/public/mcp/chatgpt`), checks the listing limits, and writes `dist/renoise-openai-<version>.zip` for upload at platform.openai.com. Reviewer credentials go in the dashboard, never in the package.

## How the plugin runs Renoise

Every Renoise operation in a conversation (models, estimates, generation, uploads, media analysis, results) goes through the remote **Renoise MCP server** at `https://renoise.ai/api/public/mcp`, declared once in `mcp.json` for Claude Code, Codex, and the OpenAI directories. The same server backs the claude.ai and ChatGPT connectors, so every host sees the same tools, in-chat widgets, and approval rule for paid work. You sign in once with OAuth.

## Native Renoise CLI

The native Go CLI is optional: it is for your own terminal, scripts, and CI, the annotation board, the local helpers, and the Claude Code Credits statusLine. Conversations never generate through it. Hosted Renoise Agent uses portable Skills plus its own typed capabilities and does not install or execute this CLI. To install it, select **Setup / Account** in Claude Desktop Cowork or Codex/ChatGPT Desktop, or run `/renoise:setup` in Claude Code. The Agent handles detection, installation, browser sign-in, and verification; the user only approves installation and authorizes Renoise in the browser. Setup detects macOS/Windows/Linux and x64/ARM64, compares the installed CLI contract/version with the latest release, and previews the archive and user-local target. After confirmation, the same path installs or updates the matching `.tar.gz`/`.zip`, verifies `checksums.txt` and required commands before replacement, and rolls back a failed replacement. The default targets are `~/.local/bin/renoise` on macOS/Linux and `%LOCALAPPDATA%\Renoise\bin\renoise.exe` on Windows. It never updates in the background; any binary replacement or PATH change requires approval, and PATH changes require a Desktop restart.

Manual downloads are listed in `https://download.renoise.ai/cli/latest.json`; verify the matching version directory's `checksums.txt` before extracting the binary.

Plugin updates remain owned by each host's plugin manager. CLI recovery happens on use but never replaces a binary without approval, so the two release tracks do not silently modify each other. There is no per-session setup notification. `renoise auth login --web` opens account authorization in the browser and stores the shared credential securely without terminal key entry; `RENOISE_API_KEY` remains the override for CI and containers. The local-only `renoise-cli` Skill queries live capabilities. Creative Skills keep researched routing and prompting profiles, but never duplicate availability, defaults, roles, limits, or other hard capability data; unknown models safely fall back to their live guidance and default status.

`skills/manifest.json` classifies Skills by runtime. Hosted Renoise Agent loads only portable source files whose required capabilities are available; it never loads local CLI or MCP App entries. Hosted execution uses its typed capabilities directly and does not run the native CLI or local MCP App.

### Standalone Skills package

The canonical `skills/` tree is also a dependency-free `@renoise/skills` package, so hosted runtimes can update official Skills without installing Canvas, React, or the plugin runtime. With pnpm, pin a reviewed commit and its package subdirectory:

```json
{
  "@renoise/skills": "github:renoise-ai/renoise-plugins-official#<commit>&path:/skills"
}
```

The existing `@renoise/plugin/skills/...` files remain available for plugin hosts; both packages use this same source tree. Manifest paths retain their `skills/` prefix for plugin compatibility, so subdirectory-package consumers remove exactly that one prefix when resolving files.

Interactive account and CLI defaults are available through:

```bash
renoise settings
```

## Renoise annotation board

Codex Desktop can open a focused Renoise annotation board for images and exact video frames. Media stays fixed while the user adds pen, arrow, shape, text, or numbered-pin marks, captures annotated snapshots into the intent input, and submits a structured revision request with source provenance and video timecodes.

The first render creates a pending session. The widget displays the exact project directory and does not read or write it until the user clicks **Approve**. State then stays under `<project>/.renoise/whiteboard/`; board JSON stores only opaque asset IDs and page-relative paths, while the original media bytes live under `pages/<pageId>/assets/`. Every tool call is bound to the opaque session, document writes use revision CAS, and model-facing media insertion accepts only same-session assets or validated Renoise task-result contracts.

The annotation board is an intent-capture surface rather than a replacement for the Renoise app's node graph, player, or timeline. AI HTML and Slides are intentionally not included.

The model-visible launch result contains only the exact project directory awaiting approval; the app-only approval call resolves the server-held pending session atomically, so session IDs and authorization nonces never round-trip through host-rendered tool output. Authorization does not require the optional MCP Apps initialize extension because some compatible desktop hosts render MCP Apps without declaring it; app-only tool visibility plus the server-held pending directory form the boundary. The `mcp.json` entry intentionally uses plugin-root-relative paths (`features/canvas/dist/server.mjs`, `cwd: "./"`), which Agent Plugins hosts such as Codex resolve against the installed plugin root. Claude Code launches stdio servers from the user's project directory instead, so `.claude-plugin/plugin.json` overrides only the whiteboard entry with `${CLAUDE_PLUGIN_ROOT}/features/canvas/dist/server.mjs`. `tests/canvas/build-and-package.test.mjs` locks in both launch contracts.

After approval, the MCP server issues the widget a short-lived, session-scoped capability for an ephemeral loopback media gateway. The gateway additionally rejects any request whose `Host` header is not the gateway's own loopback host:port, as a DNS-rebinding defense. Image/video imports go directly from the widget to the approved project's asset directory as raw bytes; reloads stream verified files by opaque asset ID, and video playback supports HTTP byte ranges. Whiteboard state responses therefore remain metadata-only and do not embed previews or complete media as base64. The gateway never exposes an absolute filesystem path, validates page membership, size, signature, and SHA-256, and expires with the canvas session. When the Codex app sandbox cannot reach loopback, import and reload automatically use replay-safe 24 KiB MCP chunks instead. Those chunks are transport-only: the server assembles them directly into the same project-local asset file, while board JSON continues to store only opaque relative references.

Videos are imported only through the explicit video-import action and remain opaque page-local MP4/WebM assets. Fabric renders a poster card rather than decoding video in the canvas. Selecting media changes only the effective revision target; it never opens the media inspector. Captured frames record the source video asset ID, source SHA-256, and the native player's exact millisecond timecode, then return the user to annotation and revision-intent entry. The default video limit is 250 MB.

Plugin maintainers can run `npm run validate:plugin` to execute the official plugin-creator validator. The helper uses the installed Codex validator and an isolated temporary Python environment, leaving the repository and user Python installation unchanged.

## Environment Variables

| Variable | Required By | Description |
|----------|------------|-------------|
| `RENOISE_API_KEY` | Optional override for all Renoise tools | CI/container or host-secret override. Interactive setup prefers the credential securely saved by `renoise auth login`. |
| `RENOISE_TASK_RESULTS_DIR` | Whiteboard tests only | Explicit local test adapter for `<taskId>.json` fixtures. The production server bundle compiles this adapter away; it is honored only by the unminified test build. Production insertion calls `renoise task result <id> --json`. |
| `RENOISE_WHITEBOARD_MAX_VIDEO_BYTES` | Optional whiteboard limit | Maximum imported MP4/WebM byte size. Defaults to 262144000 (250 MB); accepted range is 1 MB–2 GB. |

## Model routing sources

What `skills/model-routing` is based on; kept here for maintainers, so the agent does not load it with every routing decision.

For current availability, parameter combinations and cost, check the live Renoise model contract and quote. A result on one benchmark does not establish the best mode for another task.

The December 2026 routing update uses the [HappyWan API](https://help.aliyun.com/zh/model-studio/happywan-video-generation-api-reference) and [prompt guide](https://help.aliyun.com/zh/model-studio/happywan-video-generation-prompt-guide), the [Seedance 2.5 and 2.6 guide](https://docs.byteplus.com/en/docs/modelark/seedance-2-6), [Midjourney Style Reference](https://docs.midjourney.com/hc/en-us/articles/32180011136653-Style-Reference), [GPT Image prompting](https://developers.openai.com/api/docs/guides/image-prompting) and [Nano Banana 3 overview](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/). The [HumanCtrl-Bench study](https://arxiv.org/html/2611.36824v1) distinguishes target identity from source clothing preservation. It does not compare HappyWan or establish a universal winner for edits versus fresh takes.

Primary guidance:

- OpenAI GPT Image: https://openai.com/index/introducing-chatgpt-images-2-5/, https://developers.openai.com/api/docs/models/gpt-image-2.5-flare, https://developers.openai.com/api/docs/models/gpt-image-2.5-sunburst, https://developers.openai.com/api/docs/guides/image-generation, and https://developers.openai.com/cookbook/examples/multimodal/image-gen-models-prompting-guide
- Google Gemini image: https://ai.google.dev/gemini-api/docs/image-generation and https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana
- Midjourney prompting/version docs: https://docs.midjourney.com/hc/en-us/articles/32023408776205-Prompt-Basics, https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version, and https://updates.midjourney.com/version-8-2/; style reference and 2K: live Renoise model guidance (2026-11-23)
- ByteDance Seedream: https://seed.bytedance.com/en/blog/deeper-thinking-more-accurate-generation-introducing-seedream-5-0-lite and https://seed.bytedance.com/en/blog/beyond-generation-it-understands-design-introducing-seedream-5-0-pro and https://seed.bytedance.com/en/blog/more-realistic-images-more-stable-editing-across-100-rounds-introducing-seedream-5-5
- Wan 3.0 / Wan 3.0 Prime: live Renoise model guidance and per-second credit pricing (2026-10-13). Reference audio as a lip-sync track: https://runware.ai/docs/models/alibaba-wan3-0/guides/video-and-audio-references.md
- BytePlus Seedance 2.5 and 2.0 prompt guides: https://docs.byteplus.com/en/docs/ModelArk/2607689 and https://docs.byteplus.com/en/docs/ModelArk/2222480
- MiniMax H3 family: https://www.minimax.io/blog/minimax-h3, https://platform.minimax.io/docs/guides/video-generation, https://huggingface.co/MiniMaxAI/MiniMax-H3/tree/main/docs, and https://blog.fal.ai/introducing-h3-max-by-fal/
- Topaz Starlight 2.7: https://developer.topazlabs.com/video-models/upscaling-and-enhancement/generative/starlight-2.7
- FLUX 3 Video / Max: https://docs.bfl.ml/flux_3/flux3_overview and live Renoise model guidance and per-second credit pricing (2026-10-23)
- OmniHuman 2.0: live Renoise model guidance and the BytePlus OmniHuman 2.0 contract behind it (2026-10-23).
- Gemini Omni: https://ai.google.dev/gemini-api/docs/omni
- Lyria: https://ai.google.dev/gemini-api/docs/music-generation, https://deepmind.google/models/lyria/prompt-guide/, and https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-lyria-3-pro
- Seed Audio: https://seed.bytedance.com/en/blog/introducing-seed-audio-1-5-audio-creation-for-professional-production, live Renoise model guidance (2026-12-01), https://seed.bytedance.com/en/blog/from-speech-to-audio-creation-introducing-the-seed-audio-1-0-audio-creation-model and https://docs.byteplus.com/en/docs/byteplusvoice/seedaudio-01
- Suno V6 (generate, cover, extend, accompaniment, replace section): live Renoise model guidance (2026-11-20, replace section 2026-11-23) and https://artificialanalysis.ai/music/arena?tab=leaderboard
- Mureka Song 9 and ElevenLabs Sound Effects: live Renoise model guidance (2026-10-23), https://platform.mureka.ai/docs/api/operations/post-v1-song-generate.html, and https://elevenlabs.io/docs/capabilities/sound-effects
- ElevenLabs Dubbing: live Renoise model guidance (2026-11-18) and https://elevenlabs.io/docs/capabilities/dubbing
- Independent preference evidence: https://artificialanalysis.ai/image/leaderboard/text-to-image, https://artificialanalysis.ai/image/leaderboard/editing, https://artificialanalysis.ai/video/leaderboard/text-to-video, https://artificialanalysis.ai/video/leaderboard/image-to-video, and https://artificialanalysis.ai/video/leaderboard/video-editing

## Version & upgrading

### 1.39.3

- For expressive voiceovers and recurring characters, `model-routing` can now choose ElevenLabs TTS when the live model supports the requested voice. It keeps supplied performances intact when the user asks to play the recording.
- For a finished talking shot, the guide first checks the dialogue and timing. Where available, Eleven Lipsync can repair the affected shot with its original audio or an approved replacement mix.

### 1.39.2

- `model-routing`: video upscaling routes to Topaz Starlight 2.7 (`upscale-video-topaz-starlight-2.7`), which replaces 2.6 with the same limits, price and options. Its `sharpness` scale is softer at the same number (3 is about 2.6's 1). 2.6 and 2.5 stay callable by name and are not routed.

### 1.39.1

- Removed Grok image and video recommendations from model routing.

### 1.39.0

- `model-routing` prefers Fish Audio S3 Pro for a single authorized voice reference and Drama 3 for expressive lines when available. Seed Audio 1.5 handles multiple references, sound scenes and the fallback for older servers.

### 1.38.0

- `model-routing`: a real person from the user's photo keeps their face and body. A new section, Real People From a Photo, routes re-posing, re-dressing or placing that person in a new scene or template to GPT Image 2.6 (Seedream only when the person stays untouched and only the rest of the photo changes), and asks the agent to reference the photo instead of describing the face, add an identity lock with explicit anti-retouching wording, keep the body as in the photo, lead with an upright head-and-shoulders crop, render small-in-frame people at 2k, skip intermediate person images a workflow does not need, and check the face before delivering. Seedream's routing row no longer covers portraits of real people.

### 1.37.1

- `model-routing`: ElevenLabs TTS (`eleven-tts-v4`) is no longer routed. Acted single-speaker lines and voices cloned from authorized clips go to Seed Audio 1.5 (`seed-audio-1.5`) as a speech-only scene, with up to 6 voice references; plain reads of exact lines stay on Gemini TTS. The voice-consent rule moves to the Seed Audio section.

### 1.37.0

- `model-routing`: complete sound scenes with spoken lines route to Seed Audio 1.5 (`seed-audio-1.5`): up to 6 minutes per generation, up to 6 voice references, timing control over music, effects, and ambience as well as dialogue, and stronger multilingual speech. It also voices a silent video from a `reference_video`, and with `speech.mode: "dubbing"` returns a translated speech track (use `eleven-dubbing-v1` for a finished dubbed mp4). It replaces Seed Audio 1.0, which is no longer routed. Every spoken line must be written out word for word; sound effects and ambience without speech go to `eleven-sfx-v2`.

### 1.36.1

- `model-routing`: video upscaling routes to Topaz Starlight Precise 2.6 (`upscale-video-topaz-starlight-2.6`), which replaces 2.5: 1–150 second sources priced per source frame, optional `sharpness` 1–5 and `outputFps` 30/60 (interpolates up from a slower source; leave it out to keep the source rate). 2.5 stays callable by name for API clients only.

### 1.36.0

- `video-remake`'s sound rules now cover a template's own soundtrack, so a template only names its original track instead of saying what each model does with audio. A result keeps the model's own sound by default. A template's original track is never a generation reference; with a shell it replaces the model's sound in the edit, and the model makes picture only where it has an audio switch. Without a shell, the model's own sound is delivered and the user is told the track could not be added.

### 1.35.0

- `model-routing`: putting the user's person into a reference video (a face-swap or person-swap template, or `video-remake`'s person swap) routes to `seedance-2.5-flash` at 720p, over a template's own 480p: at 480p a full-body face is too small to keep the photo's likeness. The full model is for 1080p or more references than Flash takes, and a Seedance 2.5 Unlimited allowance that covers the task is kept.

### 1.34.1

- `video-remake` person swap: the user's photos own the whole person, clothes, shoes and accessories included. The replaced person's own clothes are no longer kept by default or listed among what stays the same, since keeping them keeps that person and their face shows through. Their outfit is kept only when the user asks for it or the photos show no clothes.

### 1.34.0

- `video-remake` gets a person-swap route (换脸, "put me in this video"): when only a person in the source changes, the agent edits the source with the model's edit form instead of making a new video from it, attaches the user's own photos, and writes a short edit prompt that keeps everything else and does not re-tell the action or describe the face. Shots that lose the face are redone one cut at a time. Sound follows the existing rule: the model's own sound, and the source's track put back only when a released song has to be kept out. The measured route edits a unit whose only change is such a person instead of opening it on a keyframe.
- A person's face is no longer redrawn by an image model to clean up a poor photo (1.33.2): every redraw moves it away from the photo. It is only cropped, and the agent asks for a clearer photo when it is too poor to recognize. Products, props and places may still get a clean generated version.

### 1.33.3

- `model-routing`: MAGI-2 (`magi-2`) gets a video row and a prompting section, used when the user names it (1080p only, native audio always on, references described in words). A model the user names that this guide does not list is checked with `list_models` or `estimate_cost` before the agent says it is unavailable.

### 1.33.2

- A user's image is looked at before it becomes a reference, since its flaws come back in the result. One that carries the user's product, face or character is kept but cleaned up first (cropped, or remade cleanly with an image model and shown); one that only suggests a look is described in the prompt instead of attached. The agent says so in one sentence and puts the fixing step in the plan and the estimate. `video-remake` makes a clean slot image from a poor replacement photo.

### 1.33.1

- `model-routing`: Midjourney V8.1 / V8.2 default to `2k`, and `1k` is for quick or cheaper drafts. One Midjourney task returns four candidates, so four images are one task, not four. Needs youmeng #2205.
- Matching a supplied image's style on Midjourney now pairs the `style_reference` with a written 60–90 word style paragraph (rendering, shapes and edges, palette, lighting, framing and mood) at the start of the prompt, reused word for word across a series. A reference with only "match this style" drifts toward generic realism. Text and watermarks are excluded by default (rePlaylet #413), so prompts carry no `--no`.

### 1.33.0

- `model-routing` routes "new content in the exact style of a supplied image" to `mj-v8.2` with that image as a `style_reference` (Midjourney `--sref`), and the Midjourney prompting notes say to keep style words out of the prompt when a style reference carries the look, to reuse one style reference across a series, and to choose `2k` (native high resolution on V8.1 / V8.2) for HD, print, or large output. Needs the Renoise backend that accepts `style_reference` and MJ `2k` (youmeng #2180).
- Midjourney prompts are written in plain English without CLI flags (`--ar`, `--v`, `--hd`, `--stylize`, `--sref`; ratio, resolution and reference roles go in task fields). Isolated concept assets (characters, weapons, props, vehicles) get `solid grey background, concept art design` unless a setting is asked for, while scenes and interiors describe depth and lighting instead; carrying one world across subject types translates its physical materials into the new object alongside the shared `style_reference`.

### 1.32.0

- `model-routing` routes `suno-v6-replace-section`: rewrite the part of a user's track between two timestamps (`song.startSec` / `song.endSec`) with new words or music. It returns only the regenerated section (around the range, usually somewhat longer), in two takes; the agent tells the user before submitting.

### 1.31.2

- `director` no longer claims requests to edit existing talking-head footage (剪口播): its description drops "口播视频" and says that cutting, captioning and packaging talking-head clips belong elsewhere, so those requests reach the editing skill.

### 1.31.1

- `model-routing` sends all music to `suno-v6`, instrumentals, score cues, jingles and beds included: it ranks first on both the vocal and the instrumental boards of the Artificial Analysis Music Arena (October 2026), where Lyria 3 Pro sits level with Mureka behind it. Beds use custom mode with `song.instrumental` and an approximate `song.durationSec`. `lyria-pro` stays for music guided by an image, or when the user names it.

### 1.31.0

- `model-routing` routes Suno V6. Vocal songs, from a theme or from exact lyrics, go to `suno-v6`, which returns two takes per task for the user to pick; `mureka-song-9` stays for a sung-lyrics song in another voice, and `lyria-pro` keeps instrumentals, cues, and beds. A track the user supplies can be covered in a new style (`suno-v6-cover`), continued from a given second (`suno-v6-extend`), or given a backing arrangement (`suno-v6-accompaniment`); the source must be the user's own or authorized, never a released song.

### 1.30.0

- `model-routing` names `seedream-5-5` in the image decision table: general photorealistic and commercial images, a series of local edits on one image, and transparent-background assets. It is mid-pack on blind text-to-image preference (Artificial Analysis, November 2026), so peak-quality work still goes to `gpt-image-2.6-sunburst`.

### 1.29.0

- Digital humans route to `wan3.0-video` through the `ai-avatar` skill: takes of up to 30 seconds joined in order, and a given voice track (the user's recording, a cloned voiceover, a song) cut into pieces of at most 15 seconds that each take lip-syncs to as reference audio. `omnihuman-2.0` stays routable only when the user names it. Dubbing an on-camera presenter and the `director` talking-head segments follow the same chain.

### 1.28.0

- `model-routing` routes two new ElevenLabs models. `eleven-dubbing-v1` dubs a video into another language: the prompt is only the target language code, one language per task, billed per second of the source; it does not re-time lips, so an on-camera presenter whose mouth must match goes through text-to-speech plus `omnihuman-2.0`. `eleven-tts-v4` takes acted single-speaker lines with inline audio tags, or speaks given lines in a voice cloned from 1–5 authorized clips (passed as reference audio instead of `voice`). OmniHuman's voice track now points to it for cloned voices; Seed Audio keeps complete scenes and more than two speakers.

### 1.27.1

- `video-remake` works around failures itself before involving the user: an `OUTPUT_AUDIO_SENSITIVE` failure is redone right away without the song, keeping the song out of the audio is the agent's call, the source's own track goes back in the edit by default, and a source too long for one generation without a shell is remade in the part that fits. What it settled on its own is named in one line at delivery.

### 1.27.0

- `video-remake` keeps a released song out of generated audio. When `analyze_media` warns that the source's music sounds like a commercial song, the remake mutes a copy of the source for the reference (or turns generated audio off) and puts the sound back in the edit: the source's own track when the user wants it, otherwise a music bed. Seedance models fail such tasks with `OUTPUT_AUDIO_SENSITIVE` after minutes of waiting. Other models do not check, but a result that imitates the song can still be claimed when posted.
- `OUTPUT_AUDIO_SENSITIVE` is no longer a stop: the remake explains it is the soundtrack, not the picture, and redoes it once without the song. `director` says the same, and that acting on the music warning is not a pre-screen.

### 1.26.0

- The skills keep only craft: approval, task tracking, delivery format and the step-by-step host plumbing ("hand it to the active host workflow") now live in the Renoise tools' instructions and the agent's own, so `director`, `video-remake` and `video-fission` no longer disagree with them.
- The agent checks picture and sound itself (stills, contact sheets, measurements, transcription, `rn` checks); no skill tells it that it cannot watch or listen or hands the check to the user.
- `director` is a router over four short files. `references/prompt-craft.md` is rewritten from the current official guides (Wan 3.0, Kling 4.0, Gemini Omni) and tested Seedance 2.5 practice: start short and add control where it fails, one action and one named camera move per shot, one job per reference with what not to take, music added at the edit, positive constraints instead of negative lists. Structure, length and timestamps belong to the selected model's brief in `model-routing`. The six-dimension formula, the per-scenario prompt templates and the 15-second mega-prompt timeline are gone.
- `references/commercial.md` replaces `commercial/` (INDEX and Scenarios B, C, D): selling points as actions, product shots and brand films, and the UGC hooks, demos and authenticity rules.
- `storyboard-sheet` is part of `director`'s narrative workflow (short-drama structure, storyboard sheets and shot lists), together with the character, prop and location anchors that were in `visual-dev.md`.
- `video-fission` routes its model through `model-routing` among those that take a reference video, instead of requiring MiniMax H3 Max.
- `model-routing`'s research sources move to this README ("Model routing sources"), out of what the agent loads. The `/renoise:add-credits` command is removed; the statusLine and setup point to https://www.renoise.ai/pricing.
- Removed `storyboard-sheet` (now in `director`), `video-download` (yt-dlp is named where a link is used) and the `renoise-cli` helper scripts: local editing and checks use the rn kit (`uv tool install "renoise-kit[all]"`).

### 1.25.0

- `model-routing`: Seedream 5.5 can return a transparent background. Ask for it in the prompt (the brief gives the sentence to end with) and the PNG comes back with an alpha channel, so logos, stickers, cut-out subjects and overlays no longer need a separate cut-out step. Without the ask the background stays opaque.

### 1.24.0

- `model-routing` adds Seedream 5.5 to the Seedream prompting brief: one change per round for multi-round local edits, plain realistic lighting and skin, and no transparent-PNG promise (Renoise returns opaque images). General photorealistic and commercial images still go to the live image default, which Renoise now sets to Seedream 5.5.

### 1.23.0

- `model-routing` routes only the newest generation of each family: Google-family image work goes to `nano-banana-2.1` (Nano Banana 2 is left for when the user names it), and the expired Seedream 5.0 Lite row is gone. Video adds Kling 4.0 / 4.0 Omni (3–30 seconds, up to 4K, reference images and videos, about Seedance 2.5's per-second price) and Vidu Q4 (image-driven, 2K/4K); FLUX 3 Video is the cheapest 2K/4K single shot, no longer described as the only 4K model. When several rows fit, the most specific one wins.
- `director` makes clear that choosing a video model under the host's remake routing rule is not a moderation pre-screen.

### 1.22.0

- `video-remake` has two routes, chosen by the source. A short, single-scene source with no text to rebuild keeps the single-generation route (faster, cheaper); a long, multi-scene or text-heavy one, or several subjects that must hold across shots, takes the measured route when a shell with rn is available (the Renoise sandbox, or a local shell where its `doctor.py` passes), following `references/measured.md`: the source measured shot by shot, an approved keyframe for every generated shot, generation in units that each carry their own source clip, checked against the source and put back on its timeline with rn. Without a shell it keeps the single-generation route. Rounds are batched (all units at once, every failing unit regenerated together), background scripts are waited for without fixed sleeps, and the cut keeps the generated footage's resolution unless the user asks for more.
- The manifest gains `sandboxFiles`: a portable skill's scripts, installed only where a shell runs them; its text stays runtime-neutral.

### 1.21.0

- GPT Image 2.6 replaces 2.5 in model routing. A GPT Image request that names no version goes to GPT Image 2.6 Sunburst, and Flare only when asked. Animated GIFs (loops, stickers, reaction images) route to 2.6 Sunburst with GIF output. 2.5 is no longer routed.

### 1.20.0

- New internal skill `creative-direction`, read by the director before it plans an original piece: ads, brand films, UGC, short films, MV, explainers, motion graphics.
  - It asks for one idea taken from the subject's own world, said in one sentence.
  - It lists the defaults AI video falls into: aerial openings, teal-and-orange, slow motion everywhere, the narrator stating the benefit, the logo-and-tagline ending.
  - The plan is checked against those defaults before any credits are spent.
  - Boldness goes in one place, and prompts name the specifics so the idea survives generation.
- Whatever the user, a reference, a template or the brand fixes always wins. Remakes, templates and variants do not use it.

### 1.19.0

- `digital-human-koubo`, `promo-video`, `pixel-breakdown`, `vibe-knowledge` and `talking-head-editor` leave this plugin. They need a shell and their scripts, so Renoise now serves them itself: in a conversation with the Renoise tools, `search_skills` finds them and `load_skill` puts each one into the user's Renoise sandbox (Director Mode, for subscribers). renoise-skills, where they were fetched from, is archived.

### 1.18.1

- `model-routing`: Gemini TTS prompts carry only the words to be spoken. A delivery direction in front of the lines ("Say warmly: ...") is read aloud with them, so the tone now comes from the chosen voice and pacing from punctuation.

### 1.18.0

- `model-routing` routes voice-overs, narration and two-person dialogue read from exact lines to `gemini-3.8-flash-tts` (30 preset voices, or two speakers with a voice each; priced by text length), including the voice track for OmniHuman 2.0. Seed Audio keeps complete sound scenes, cloned voices from an authorized reference, and more than two speakers.

### 1.17.0

- New `talking-head-editor` from renoise-skills: edits talking-head footage the user filmed into a finished MP4 or a JianYing (剪映) draft, from transcription and pause removal to B-roll, captions, word art, sound effects and music, in a refined or variety-show style. Renoise generation is optional (B-roll, a digital presenter) and asks before spending credits. It follows the `stable` branch like the other renoise-skills skills and needs a shell.

### 1.16.0

- New `vibe-knowledge` from renoise-skills: narrated knowledge shorts (45 s – 5 min, 16:9 1080p60) from one knowledge point, with a sourced fact sheet, a Renoise voiceover aligned word by word, 44 code-drawn visual styles and an optional tier of Renoise stills, shots and sound effects. It follows the `stable` branch like the other renoise-skills skills and needs a shell; without one it stops before any paid step.

### 1.15.1

- `renoise-setup` no longer starts the Renoise sign-in from the agent's own shell. In ChatGPT / Codex Desktop it used to run `codex mcp login renoise`: the browser returned to that command's one-time localhost callback, the command had ended, and Renoise stayed "Not logged in" although the user approved. Setup now asks the user to connect from the host's settings (Plugins in ChatGPT / Codex Desktop, Settings → Connectors in Claude Desktop and Cowork) or, for Codex CLI and OpenClaw, to run the login in their own terminal. It also names the Renoise marketplace plugin as the one to install in ChatGPT / Codex Desktop; the directory listing points to the review entry without the sandbox tools.

### 1.15.0

- `digital-human-koubo` and `promo-video` follow the `stable` branch of renoise-skills instead of a pinned commit. renoise-skills moves `stable` to each main commit whose CI passed, so a fix to those skills reaches every agent without a release here. The agent looks up the commit `stable` is on and keeps one copy per commit in `~/.cache/renoise-skills/<commit>/`; offline or rate-limited, it uses the copy it has. A new skill or a changed description still needs a release here.
- New `pixel-breakdown` from renoise-skills: 16:9 pixel-art breakdown episodes (60–90 s plus a 3:4 cover) of a viral clip the user is authorized to use and its AI remake. It needs a shell; without one it stops before any paid step.

### 1.14.0

- Two skills from [renoise-skills](https://github.com/renoise-ai/renoise-skills): `digital-human-koubo` (talking-head videos with a digital presenter: the user's photo or an AI host, 15-second takes generated on Renoise, listen-back, word alignment and Remotion packaging) and `promo-video` (promo, launch and brand films rendered with Remotion). Their scripts, templates and assets are too large to ship in every install, so each skill here is a short pointer: on first use the agent downloads renoise-skills at a pinned commit into `~/.cache/renoise-skills/<commit>/` and follows the full skill from there, in the Renoise sandbox or the user's own shell. Without a shell, digital-human-koubo stops after the script and generation, and promo-video hands over to the director.

### 1.13.0

- model-routing routes digital-human work (talking head, presenter monologue, dubbed avatar, lip-synced song) to OmniHuman 2.0 (`omnihuman-2.0`): one portrait plus one driving voice audio, as long as the audio. Its prompting notes say to make the voice track first (usually with Seed Audio) and not to pass duration, ratio or resolution. The director's UGC scenario uses it for segments that are mostly talking to camera, need one exact or cloned voice, or run longer than a clip.
- model-routing adds Mureka Song 9 (`mureka-song-9`) for vocal songs sung from exact lyrics and ElevenLabs Sound Effects (`eleven-sfx-v2`) for single effects of an exact 1–30 second length; Lyria stays the music default and Seed Audio keeps speech-led sound scenes. FLUX 3 Video (`flux-3-video`) takes single shots delivered at 2K or 4K from text or frames, the only live 4K model; FLUX 3 Max (`flux-3-max`) is its higher-cost 720p/1080p tier, chosen when the user asks for it. ElevenLabs Music stays unrouted until its commercial licence through Renoise is confirmed.

### 1.12.0

- The director plans before it makes anything: what would make the piece good, each part with what it shows and whether it is generated or built, told to the user in a few lines; the host decides whether to wait for an OK. code-built-video adds three habits: one timeline that both picture and sound read (sound effects made from its event times), change shown as a process rather than a state swap, and one transition system for the whole piece. A host's sandbox tool may hand builds to its engineer, who reads code-built-video; the director writes that engineer's brief.
- Fewer rules, less asking. model-routing goes back to choosing and prompting generation models: the Generate or Build table is gone, and the decision is a short principle in the director (generation draws people, places, objects and their motion; code sets exact text, numbers, charts, UI and diagrams, animates graphics, and edits; keep the look the brand or source already uses). Commercial scenarios are for live-action work: ads and brand films for software, apps and services, or for brands whose own look is UI, type or illustration, go to `references/code-built-video.md`. model-routing gains References and Edits (keep identity and product anchors, keep a source's aspect ratio, convert or trim a source that breaks a live requirement with code).
- The commercial intake no longer lists questions to ask, and the narrative intake no longer ships a questionnaire: decide what the brief leaves open from the brief and its references, state the choices in the plan, and ask only for what cannot be inferred and blocks the work.

### 1.11.0

- Generate or build: model-routing decides, per layer, what to generate and what to build in code before it picks a model. Text, numbers, charts, maps, UI, diagrams, logos and slideshows of the user's media are built in code (exact, editable, no generation credits); characters, performances, places, products and worlds in any style (live action, anime, cartoon, illustration, stylized 3D) are generated; ads mix both. Without a shell, the skills generate only what generation does well and never ask a video model for exact text or numbers.
- The director routes motion graphics, kinetic typography, explainers, data, map and UI videos, logo reveals and slideshows to a new framework-free reference, `references/code-built-video.md`: a default stack (HTML/SVG/canvas rendered frame by frame with headless Chromium, Manim, ffmpeg), frame-driven timing, layout and motion rules, compositing over generated footage, and a bounded verify-before-delivery loop.

### 1.10.1

- Follows the Renoise MCP tool update: `search_materials` is now `search_media` (`query` instead of `search`), and `estimate_cost` takes the same `tasks` you will give `create_tasks` instead of flat parameters. The annotation board estimates an automatic-duration source-video edit by passing that exact task (`duration: -1` with the source video attached).
- A video the user links to (X, YouTube, TikTok, Douyin and other video pages) can be the source of a remake, variants or analysis: with a shell (the host's own or the Renoise cloud sandbox), the skills download it with yt-dlp and save it as a material instead of asking for an upload.
- The task card shows generation results; `show_result` is only for an edited cut or a final pick across several generations.
- The Renoise cloud sandbox (`sandbox_exec`, `sandbox_agent`) is for subscribers. The first sandbox call after this server update starts a fresh sandbox, so files from earlier calls are gone.

### 1.10.0

- Conversations now run Renoise through the remote Renoise MCP server on every host (`mcp.json`), the same tools and approval rule as the claude.ai and ChatGPT connectors. Sign in once with OAuth (`/mcp` in Claude Code); the CLI is no longer needed to generate.
- The annotation board uploads, estimates, and generates through the MCP tools, including automatic-duration source-video edits.
- `renoise-cli` is now the terminal/scripts skill; its CLI generation walkthroughs are removed.
- One manifest (`plugin.json`, Agent Plugins) replaces `.codex-plugin/plugin.json`, and one `mcp.json` replaces `.mcp.json`; the ChatGPT Directory upload is built from them (`npm run build:openai`).

### 1.9.6

- Music routes to Lyria 3 Pro (`lyria-pro`), which composes complete songs of up to about 3 minutes and replaces Lyria 3 Clip. The composer brief now states a target length (approximate; there is no duration parameter) and labels song sections.
- Model routing refreshed against the live lineup: Nano Banana 2 Lite and Nano Banana Pro are no longer routed (fast drafts go to `grok-image`; peak-quality and brand work stays on GPT Image 2.5 Sunburst), and Wan 3.0 / Wan 3.0 Prime are routed for budget multimodal video with a single-shot prompt style.

### 1.9.5

- A cloud sandbox tool the host exposes (such as a `sandbox_exec` MCP tool) counts as a shell, so chat-only hosts with one also edit with code. Video remakes may measure the source in a shell (cuts, beats, loudness, frames) to complement the required media analysis.

### 1.9.4

- Hosts with a shell (Claude Code, Codex, desktop agents) can now combine Renoise generation with their own code for editing, compositing, motion graphics, music and mixing. The director and video-remake Skills no longer forbid local executables; hosts without a shell are unchanged.

### 1.9.3

- Aligned model routing with live contracts: H3 Max can use image/video/audio references, Turbo cannot; generic GPT Image 2.5 routes to Sunburst, and image defaults and Seedream limits are resolved live.

### 1.9.2

- Updated local analysis guidance for CLI v0.7.5: 15–60 MiB videos use Colorist's inline-media offload path. Videos above 60 MiB still use the legacy temporary upload path; this release does not change generation approval behavior.

### 1.9.1

- Routed GPT Image requests to GPT Image 2.5 and stopped automatically selecting older model generations.

### 1.9.0

- Added Renoise Visual Edit for structured image and video-frame annotation in Codex Desktop.
- Added project-local media persistence, Renoise material references, and source-aware revision handoff.

### 1.8.0

- Refreshed model routing, removed obsolete recommendations, and added H3 Max, H3 Max Turbo, and Topaz Starlight guidance.
- Improved automatic discovery of the internal model-routing skill.

### 1.7.0

- Split reference-video recreation (`复刻视频` / `剪同款`) into the standalone portable `video-remake` skill.

### 1.6.0

- Added `video-fission` for one- or two-axis controlled experiments with one batch approval.
- Slimmed `director` into a route-first entry point with lazily loaded narrative and commercial workflows.

### 1.5.0

- Added Seedance 2.5 and MiniMax H3 routing, reference workflows, and model-specific prompting guidance.
- Standardized material references on `@material:<ID>` across generation workflows.
- Refreshed routing and prompting practices for every live image, video, and audio model.

### 1.4.0

- Added task-aware model routing across image, video, and audio generation.
- Added researched prompting profiles and replacement guidance for superseded model variants.
- Kept live capabilities authoritative for availability, defaults, roles, limits, and parameters.

### 1.3.0

- Split portable `director` / `storyboard-sheet` methodology from the local-only `renoise-cli` execution Skill.
- Removed `gemini-gen`; media-analysis guidance now lives in `director`, while local analysis commands live in `renoise-cli`.
- Added `skills/manifest.json` for Hosted capability filtering and portability checks.

### 1.1.0

- Native Go `renoise` CLI integration as the single runtime for media analysis and generation, and the model-capability source.
- Plugin commands and director scripts call the native CLI directly; model capabilities are discovered at runtime.
- Unified setup checks the shared credential plus generation, Gemini, download, storyboard, QC, and post-production tool readiness.
- Native CLI adds interactive generation/settings TUIs, secure saved credentials, model capabilities, owner-scoped tasks, shell completion, and human/JSON output.

### 1.0.0

> **⚠️ Breaking change — the plugin is now named `renoise` on all hosts.**
> Earlier builds installed under the name **`video-maker`** on Codex/OpenClaw (and the pre-rename Claude Code build). Because plugin managers key installs by name, an old `video-maker` install **will not upgrade automatically** — it stays frozen on the old version until you migrate manually:
>
> - **Claude Code** — remove any old install, then install the current one, and restart:
>   ```bash
>   claude plugin uninstall video-maker@renoise-plugins-official   # only if you have this leftover
>   claude plugin uninstall renoise@renoise-plugins-official 2>/dev/null; claude plugin install renoise@renoise-plugins-official
>   ```
> - **Codex** — remove the old `video-maker` marketplace/install, add `renoise-ai/renoise-plugins-official` as shown above, install `renoise`, and restart the ChatGPT desktop app or Codex CLI.
> - **OpenClaw** — reinstall with `openclaw plugins install @renoise/plugin`.
>
> After migrating, slash commands move from `/video-maker:*` to `/renoise:*`.

**Highlights of 1.0.0**

- Unified plugin name **`renoise`** across Claude Code / Codex / OpenClaw.
- Default models and capabilities are discovered from `renoise model --json` at runtime.
- Multi-shot narrative workflow: story gate → consistency manifest (characters / props / scenes / style bible / transitions / spoken language), post-generation QC.
- New generation kinds and workflows are exposed through live CLI model capabilities.
- Model-specific reference handling follows live CLI guidance; the plugin-side facepass/original-Seedance flow and deprecated `asset`/`character` commands are retired.

## Feedback / 反馈

Hit a bug or have feedback on the experience, generation quality, or cross-shot consistency? Open an issue — the repo ships guided forms:

- 💬 **[Experience feedback](https://github.com/renoise-ai/renoise-plugins-official/issues/new?template=feedback.yml)** — usage experience, generation quality, consistency, workflow suggestions.
- 🐞 **[Bug report](https://github.com/renoise-ai/renoise-plugins-official/issues/new?template=bug_report.yml)** — reproducible defects.

When it involves a generation, include the **Task ID** (`renoise task get <id>`) and an output link/screenshot — that helps us most. Account / credits / API-key matters go to https://www.renoise.ai/developer, not the issue tracker.

有体验反馈或遇到 bug？到 **Issues → New issue** 选「💬 体验反馈」或「🐞 Bug 报告」按表单填写；涉及生成请附 **Task ID** 和产物链接/截图。账户 / 余额 / API Key 问题请到 https://www.renoise.ai/developer。
