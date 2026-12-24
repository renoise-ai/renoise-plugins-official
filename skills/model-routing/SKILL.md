---
name: model-routing
description: >
  Choose the best Renoise image, video, or audio model and write prompts for it.
  Always use before any Renoise generation estimate or task, and when the user
  asks for the best model, model comparison, model routing, which model to use,
  or “用哪个模型 / 模型选择”. Use alongside the active generation workflow;
  this Skill does not execute tasks.
user-invocable: false
metadata:
  author: renoise
  version: 0.18.0
  category: media-generation
  tags: [model-routing, prompting, image, video, audio, portable]
---

# Renoise Model Routing

Load only the reference file for the active modality. Live model capabilities are authoritative (`list_models`) for availability, roles, combinations, limits, durations, ratios, resolutions, and audio controls; this guide holds task-fit routing and provider quirks.

## Modality References

| Need | Load |
|---|---|
| Image generation or editing | `references/image.md` |
| Video (primary: HappyWan, Seedance 2.5, MAGI-2, Kling 4.5, Wan 3.0, Topaz, Dubbing) | `references/video.md` |
| Video (secondary specialists: Gemini Omni, MiniMax H3, FLUX 3, Vidu Q4, OmniHuman) | `references/video-specialists.md` |
| Music (songs, beds, covers, extends, section replacement) | `references/audio-music.md` |
| Speech, TTS, voice cloning, sound scenes, dubbing audio, or SFX | `references/audio-speech.md` |
| Putting a real person from a user photo into an image or video | Also load `references/real-people.md` |

## Routing Rules

- **Respect named models.** Keep a model the user explicitly named (or one already presented in a plan/estimate); switch only if it cannot meet the task and the user agrees. If a named model is absent from this guide, check `list_models` or `estimate_cost` before calling it unavailable.
- **Newest generation by default.** Route to the newest live generation of a family unless the user names an older one, and leave older or dominated models out of plans. The live `isDefault` model is the fallback when no specialist fits.
- **Live contract wins.** Pass only roles and parameters the Renoise deployment exposes, even if an upstream provider supports more. A selected model's prompting profile overrides generic advice.

## References, Quality, and Edits

- **Clean flawed user images before attaching.** Generation models copy defects in a reference (blur, heavy compression, color cast, watermarks, UI chrome, text overlays, tiny/cropped subjects). When the user wants the product, prop, or place kept, crop or clean it with an image model first and show the cleaned asset. For a real person's face, only crop with code (an image model redraw drifts their face; ask for a clearer photo if unrecognizable; see `references/real-people.md`). If an image only suggests a mood/look, describe it in words instead of attaching it. Never silently drop or swap a user's image—state in one sentence what you noticed and what you are using instead.
- **Keep original anchors across iterative edits.** Pass the original identity/product reference alongside the latest edit source rather than replacing it with a transformed intermediate; when reference limits are tight, keep the original anchor.
- **Match source ratio and live limits.** Keep source aspect ratio on edits/continuations when supported; convert or trim sources with code if they violate live format, size, or duration limits.

## Cross-Model Prompt & Platform Realities

- **`@material:{id}` tokens:** Place each token beside what it controls, separated by space or punctuation, and repeat it whenever that subject appears (the server maps tokens to each model's syntax and drops unattached ones). Give each reference one job and say what not to copy ("the woman's face from @material:101 only; do not copy framing, background, or light").
- **Cuts, speed, and first frames:** Many video models cut on their own—write `single continuous shot, no cuts` for one unbroken take. Soft words (`slowly`, `glides`) pull toward slow motion; specify `real-time motion` when speed matters. From a first frame, describe only what moves and how the camera moves.
- **Unwanted music, subtitles, and negative lists:** Video models often add music and subtitles unasked—add `no background music` for clips that will be edited, and `no subtitles` for dialogue. Positive framing works better than negative lists (which can error or summon named objects); keep exclusions targeted to subtitles, background music, or style drift.
- **Speech.** Keep lines verbatim. Write dialogue-heavy prompts in the target language. Where `acceptanceCriteria` is available, give each affected shot its own source ID, role (recording, voice or timing), range and critical words. For complaints compare the affected output with its source, including the mix for a cut. If a defect recurs, change the method.
- **Copyrighted subjects avoid Seedance:** Seedance has the strictest copyright filter. For video with a recognizable character, celebrity or brand logo, when the route or a template picks Seedance, use `magi-2` instead, else `wan3.0-video`, whichever takes the same inputs. Keep Seedance if the user named it or neither fits. This changes only the model: do not decline or ask for a different subject because of it.
- **Moderation:** Do not pre-screen prompts or media from politics, religion, copyright, public figures, or analysis warnings. Stop only on an explicit content-review error (`INPUT_*` / `OUTPUT_*`), report it without retrying paid creation or suggesting bypasses (`OUTPUT_AUDIO_SENSITIVE` is a soundtrack copyright match handled by `video-remake`, not a stop).
