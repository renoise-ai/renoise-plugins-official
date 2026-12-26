# Video Routing (Secondary Specialists & Named Families)

| Task | Prefer | Why |
|---|---|---|
| Repair a finished talking shot where the correct words and visible mouth movements disagree | `eleven-lipsync-v1` when live | Preserve the approved take. First check the final mix and correct any constant track offset in the edit. |
| Short 720p generation, text rendering, or 3s source-video edit within its live contract | `gemini-omni-flash` | A first frame can accompany a subject reference. A video switches to editing. |
| H3-family 2K delivery, on-screen text or brand detail | `hailuo-h3` | Full-quality tier with image/video/audio references. |
| Budget H3 shots with generic references | `hailuo-h3-max` | Borrow movement to create a new take. The original timing can change. |
| Lowest-cost H3 motion tests without generic refs | `h3-max-turbo` | Text and endpoint frames only (no generic reference image/video/audio). |
| Single 2K/4K shot from text or first(/last) frames, native sound, no other refs | `flux-3-video` | 2K and 4K are upscaled. Use for a continuous take. `flux-3-max` suits 720p/1080p requests that name it. |
| Image-driven 2K/4K video, or 1–15 ref images + optional ref audio | `vidu-q4` | Needs a first frame or reference images. Higher resolutions are slow. |

- **PixVerse V7** (`pixverse-v7`) when named. Animate an opening with `first_frame` or combine a subject, movement and audio in Fusion.
- **Muse Video 2** (`muse-video-2`) when named. For edits start with “Edit”, match the positive source duration and check frame rate and dimensions.
- **MiniMax H3.** Use `hailuo-h3-fast` for faster drafts. Choose H3 Max when its live image/video/audio reference roles fit. H3 Max Turbo supports text and first/last-frame modes, not generic references. A source video needs `reference_video`; `first_frame` alone is not equivalent.
- **OmniHuman 2.0 — the audio drives the performance.** `omnihuman-2.0` animates one portrait to a finished vocal track. Direct gestures and expression. Fits requests that name OmniHuman; HappyWan is the default for digital humans.
- **Mouth repair.** Check the final mix and correct track offsets first. Isolate the affected shot and one visible speaker. A replacement track replaces the entire mix. Check syllables, face and joins before using it.
