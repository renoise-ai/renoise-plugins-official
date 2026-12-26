# Video Routing (Secondary Specialists & Named Families)

These fit when their specific capability is needed or the user names the family; the primary models in `references/video.md` cover everything else.

| Task | Prefer | Why |
|---|---|---|
| Repair a finished talking shot where the correct words and visible mouth movements disagree | `eleven-lipsync-v1` when live | Preserve the approved take. First check the final mix and correct any constant track offset in the edit. |
| Short 720p generation, text rendering, or 3s source-video edit within its live contract | `gemini-omni-flash` | Strong short-form instruction following and conversational editing. |
| H3-family 2K delivery, on-screen text or brand detail | `hailuo-h3` | Full-quality tier with image/video/audio references. |
| Budget H3 shots with generic references | `hailuo-h3-max` | Borrow movement to create a new take. The original timing can change. |
| Lowest-cost H3 motion tests without generic refs | `h3-max-turbo` | Text and endpoint frames only (no generic reference image/video/audio). |
| Single 2K/4K shot from text or first(/last) frames, native sound, no other refs | `flux-3-video` | 2K and 4K are upscaled. Use for a continuous take. `flux-3-max` suits 720p/1080p requests that name it. |
| Image-driven 2K/4K video, or 1–15 ref images + optional ref audio | `vidu-q4` | Needs a first frame or reference images. Higher resolutions are slow. |

## Additional live models

- **H3 Fast (`hailuo-h3-fast`).** Faster H3 option when 2K is unnecessary. Choose endpoint frames or generic references, and describe motion from the starting pose.
- **PixVerse V7 (`pixverse-v7`).** For named requests use `first_frame` alone to animate an opening. Use Fusion to combine a subject, a borrowed move and an audio cue in a new composition.
- **Muse Video 2 (`muse-video-2`).** For named requests, use text or references. No endpoint frames. Set the intended ratio explicitly and omit `audioGeneration`. For an edit use one `reference_video`, match its positive duration and start the prompt with “Edit”. Check required frame rate and dimensions. Convert a copy if needed and disclose any padding. Reference video seconds cost extra.

## Provider Quirks

- **MiniMax H3 family:** Frame roles and reference roles are separate modes, one per task unless live guidance allows both. Choose H3 Max when its live image/video/audio reference roles fit; H3 Max Turbo supports text and first/last-frame modes, not generic references. A source video needs `reference_video`; `first_frame` alone is not equivalent.
- **Gemini Omni Flash:** Combine an opening with a subject reference for generation. Adding a video switches to a short edit. Isolate the change and keep the original framing.
- **OmniHuman 2.0 — the audio drives the performance.** Use `omnihuman-2.0`. Fits requests that name OmniHuman; HappyWan is the default for digital humans. Generate or supply a 4–300s speech/vocal audio track first (pure instrumental is rejected) plus one unobstructed front/three-quarter portrait (image framing = video framing). Optional prompt covers expression and gestures (the audio carries the words); omit duration, ratio, and resolution (720p, length follows audio).

- **Mouth repair.** Check the reported timestamp against the final soundtrack. Fix wrong lines, stutters, speaker swaps or cuts first. For a clear, mostly frontal speaking face, trim the affected shot at clean boundaries (1–60s) and attach it as `reference_video`. Use a short task description as `prompt`, omit duration, ratio and resolution. By default use its own audio. Optional `reference_audio` replaces the whole mix and must fit. For isolated dialogue, restore the approved final mix after repair. Review visible syllables, identity, teeth, joins and playback in the finished edit. Matching timestamps alone cannot verify lip sync. Keep the original if worse. Avoid automatic retries for singing, animation, covered faces, closed mouths or ambiguous speakers. If unavailable, offer a targeted reshoot using the digital-human flow.
