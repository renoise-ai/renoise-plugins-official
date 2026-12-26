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

Live model capabilities are authoritative. Use the relevant guide to choose by intent. Check `list_models` for the selected model's roles, combinations and limits.

## Modality References

| Need | Load |
|---|---|
| Image generation or editing | `references/image.md` |
| Video (primary: HappyWan, Seedance 2.5, MAGI-2, Kling 4.5, Topaz, Dubbing) | `references/video.md` |
| Video (mouth repair and specialists: Eleven Lipsync, Gemini Omni, Muse Video, PixVerse, MiniMax H3, FLUX 3, Vidu Q4, OmniHuman) | `references/video-specialists.md` |
| Music (songs, beds, covers, extends, section replacement) | `references/audio-music.md` |
| Speech, TTS, voice cloning, sound scenes, dubbing audio, or SFX | `references/audio-speech.md` |
| Putting a real person from a user photo into an image or video | Also load `references/real-people.md` |

- Keep a named model or approved plan. Check live availability before ruling it out. Get agreement before switching.
- Identify what must stay and what can change. If constraints conflict, explain the tradeoff before spending. Never silently turn an edit into a new take.
- For Seedance, stay on 2.5 unless the user explicitly requests 2.6 or 2.6 Flash.

## References, Quality, and Edits

- Use the original or last approved edit. Crop, pad or trim a copy only as needed. Redrawing can change faces, labels and framing.
- Reuse approved designs. Use `renoise-character-turnaround` only for new views. Never crop panels from a sheet as video first frames.
- Place each token beside its role. “Put the bottle from @material:101 on the table in @material:102. Keep the label.” Preserve selected output IDs.
- **Speech.** Keep lines verbatim. Write dialogue-heavy prompts in the target language. Where `acceptanceCriteria` is available, give each affected shot its own source ID, role (recording, voice or timing), range and critical words. For complaints compare the affected output with its source, including the mix for a cut. If a defect recurs, change the method.
- **Moderation:** Do not pre-screen prompts or media from politics, religion, copyright, public figures, or analysis warnings. Stop only on an explicit content-review error (`INPUT_*` / `OUTPUT_*`), report it without retrying paid creation or suggesting bypasses (`OUTPUT_AUDIO_SENSITIVE` is a soundtrack copyright match handled by `video-remake`, not a stop).
