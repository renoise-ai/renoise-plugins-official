---
name: model-routing
description: >
  Choose the image, video or audio model and write its prompt. Always use before any Renoise generation estimate or task, and when the user asks which model to use (用哪个模型).
user-invocable: false
metadata:
  author: renoise
  version: 0.19.0
  category: media-generation
  tags: [model-routing, prompting, image, video, audio, portable]
---

# Renoise Model Routing

Load only the reference file for the active modality. Live model capabilities are authoritative (`list_models`) for availability, roles, combinations, limits, durations, ratios, resolutions, and audio controls; this guide holds task-fit routing and provider quirks.

## Modality References

| Need | Load |
|---|---|
| Image generation or editing | `references/image.md` |
| Video (primary: HappyWan, Seedance 2.5, MAGI-2, Kling 4.5, Topaz, Dubbing) | `references/video.md` |
| Video (mouth repair and specialists: Eleven Lipsync, Gemini Omni, Muse Video, PixVerse, MiniMax H3, FLUX 3, Vidu Q4, OmniHuman) | `references/video-specialists.md` |
| Music (songs, beds, covers, extends, section replacement) | `references/audio-music.md` |
| Speech, TTS, voice cloning, sound scenes, dubbing audio, or SFX | `references/audio-speech.md` |
| Putting a real person from a user photo into an image or video | Also load `references/real-people.md` |

## Routing Rules

- **Respect named models.** Keep a model the user explicitly named (or one already presented in a plan/estimate); switch only if it cannot meet the task and the user agrees. If a named model is absent from this guide, check `list_models` or `estimate_cost` before calling it unavailable.
- **Family defaults.** Match the requested outcome and input roles first. Among compatible options honor the product defaults, turnaround and budget. HappyWan is the current choice for digital humans and person swaps. Keep Wan 3.0 only when explicitly named or continuing an approved Wan 3.0 job. For Seedance, stay on 2.5 unless the user explicitly requests 2.6 or 2.6 Flash. The live `isDefault` model is the fallback when no specialist fits.
- **Check compatibility before price.** A lower quote is useful only if it keeps the requested frame, voice, duration and edit mode. Explain any conflicting requirements before spending.
- **Live contract wins.** Pass only roles and parameters the Renoise deployment exposes, even if an upstream provider supports more. A selected model's prompting profile overrides generic advice.

## References, Quality, and Edits

- **Use the original first.** Inspect size, framing, readability and overlays. If the original works, attach it directly. Crop or pad a copy with code only where useful and keep the intended composition. A generative cleanup can change faces, logos or labels. Only commission a new still when that change is part of the brief. Explain any substitution.
- **Keep the source of truth.** Use the latest approved edit as the base and compare it with the original. Attach another identity or product reference only if needed and allowed. Never mix frame and reference modes when the model forbids it.
- **Match source ratio and live limits.** Keep source aspect ratio on edits/continuations when supported; convert or trim sources with code if they violate live format, size, or duration limits.

## Consistency Across Shots

- **Characters.** Reuse the approved design across shots. For a fictional character that needs new views, `renoise-character-turnaround` can supply a reusable sheet. For a real person follow `references/real-people.md`. When the original frame already contains the character, animate it directly.
- **Style.** Reuse the chosen look, camera language and color grade. In frame mode concentrate on movement.
- **Storyboards.** Treat a contact sheet as a plan. Never crop panels from a sheet as video first frames. Use a single approved full-resolution still for a shot that needs an opening frame.

## Cross-Model Prompt & Platform Realities

- **Reference tokens.** Place each attached token beside its job, e.g. “Place the bottle from @material:101 on the table in @material:102. Preserve the label and match the window light.” Keep each original ID or selected output. The server translates attached tokens into model syntax.
- **Cuts, speed, and first frames:** Many video models cut on their own—write `single continuous shot, no cuts` for one unbroken take. Soft words (`slowly`, `glides`) pull toward slow motion; specify `real-time motion` when speed matters. From a first frame, describe only what moves and how the camera moves.
- **Unwanted music, subtitles, and negative lists:** Video models often add music and subtitles unasked—add `no background music` for clips that will be edited, and `no subtitles` for dialogue. Positive framing works better than negative lists (which can error or summon named objects); keep exclusions targeted to subtitles, background music, or style drift.
- **Speech.** Keep lines verbatim. Write dialogue-heavy prompts in the target language. Where `acceptanceCriteria` is available, give each affected shot its own source ID, role (recording, voice or timing), range and critical words. For complaints compare the affected output with its source, including the mix for a cut. If a defect recurs, change the method.
- **Moderation:** Do not pre-screen prompts or media from politics, religion, copyright, public figures, or analysis warnings. Stop only on an explicit content-review error (`INPUT_*` / `OUTPUT_*`), report it without retrying paid creation or suggesting bypasses (`OUTPUT_AUDIO_SENSITIVE` is a soundtrack copyright match handled by `video-remake`, not a stop).
