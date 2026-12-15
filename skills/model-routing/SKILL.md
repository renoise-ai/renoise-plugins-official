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
  version: 0.15.0
  category: media-generation
  tags: [model-routing, prompting, image, video, audio, portable]
---

# Renoise Model Routing

Select by task, not by habit. Load only the reference file for the active modality, then prompt for the chosen model instead of sending every model the same generic brief.

## Load Only the Active Modality

| Need | Read |
|---|---|
| Image generation or editing | `references/image.md` |
| Video (primary models: Seedance 2.5, MAGI-2, HappyWan, Kling 4.5, Wan 3.0, Topaz, Dubbing) | `references/video.md` |
| Video (named families or secondary specialists: Gemini Omni, MiniMax H3, FLUX 3, Vidu Q4, Grok Video, OmniHuman) | `references/video-specialists.md` |
| Music (songs, beds, covers, extends, section replacement) | `references/audio-music.md` |
| Speech, TTS, voice cloning, sound scenes, dubbing audio, or SFX | `references/audio-speech.md` |
| A real person from the user's photo (face/person swap, template, portrait edit) | Also read `references/real-people.md` |

## Hard Boundary

Live model capabilities are authoritative for availability, defaults, input roles, combinations, limits, duration, ratio, resolution, and audio controls. This Skill contains only researched routing preferences and prompting styles.

1. Preserve a model explicitly named by the user, or one you presented as selected in the plan or estimate. If it cannot do the job, explain why and the replacement you propose, and switch only after the user agrees. A named model this guide does not list may still be live: check `list_models`, or run `estimate_cost` with that model, before you tell the user it is unavailable. Never say a model does not exist or cannot be used without that check.
2. Filter candidates by the live capabilities required by the task.
3. Route only to the newest live generation of a model family; older generations remain available only when the user explicitly names one.
4. Choose the best specialist in the active modality reference.
5. Use the live `isDefault` model only when no specialist clearly fits or candidates tie.
6. Inspect the selected model's live guidance before writing the final prompt.
7. Let the selected model's profile override generic prompt-craft advice when prompt structure, density, or reference wording conflicts.
8. Never pass a role or parameter merely because this guide mentions a public model capability; the Renoise deployment may expose a narrower contract.

Live availability alone is not a routing recommendation. Omit older generations, fully dominated models, and models without a clear task advantage; an explicitly named model still follows rule 1.

## References and Edits

- **Inspect every user image before attaching it.** Whatever is wrong in a reference comes back in the result (blur, heavy compression, colour cast or bad light, watermarks, UI chrome or text overlays, a subject that is small, cut off or covered). When it carries something the user wants kept (product, prop, place), fix it first: crop to the subject, or make a clean version with an image model, show it, and attach that. A person's face is the exception (see `references/real-people.md`): an image model's redraw moves it away from the photo, so only crop with code, and ask for a clearer photo when it is too poor to recognize. When an image only suggests a look or mood, write that into the prompt instead of attaching it. Never drop or swap a user's image silently: say in one sentence what you saw and what you are doing instead, and put any fixing step in the plan and estimate.
- **Keep authoritative anchors across edits.** Send the original identity or product references in every related task alongside the latest composition or edit source, state each reference's job, and never treat a transformed intermediate as the replacement. When a reference limit forces a choice, keep the original anchor.
- **Match source ratio and live limits.** For an edit or continuation, keep the source's aspect ratio when supported; analyze the source when the ratio is unknown. Check live format, duration, size, and count limits before submission and convert or trim with code first when a source breaks one.

## Spoken Language and Moderation

- **Spoken language:** Keep every spoken line verbatim in the requested or safely inferable spoken language (translating it changes the generated voice). Keep a dialogue-dense segment's whole prompt in that language so surrounding English does not pull speech toward English.
- **Moderation:** Do not pre-screen prompts or media, and never infer a moderation decision from politics, religion, copyright, public figures, or analysis warnings. Continue normally unless a tool returns an explicit content-review error (`INPUT_*` / `OUTPUT_*`); then report the actual error and stop, without retrying the paid operation or suggesting a bypass. (`OUTPUT_AUDIO_SENSITIVE` is a soundtrack copyright match handled by `video-remake`, not a stop.)

## Routing Questions

Classify before selecting: **Kind** (image / video / audio), **Operation** (create / edit / continue / interpolate / animate / upscale), **Priority** (quality / instruction following / aesthetics / identity / speed / cost), **Structure** (exact text / one shot / multi-shot / dialogue / music / audio scene), and **References** (none / image / multi-ref / video / endpoints / audio). Never call a model "best" without naming the task it is best for.
