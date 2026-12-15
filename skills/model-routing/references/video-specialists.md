# Video Routing (Secondary Specialists & Named Families)

Use only when the specific capability is needed or the user names the family—do not pick over primary models in `references/video.md`.

| Task | Prefer | Why |
|---|---|---|
| Short 720p generation, text rendering, or 3s source-video edit within its live contract | `gemini-omni-flash` | Strong short-form instruction following and conversational editing. |
| H3-family 2K delivery, high-fidelity endpoint control, or focused multimodal refs | `hailuo-h3` | Full-quality tier with image/video/audio references. |
| Fast H3-family T2V, first/last frames, or reference-to-video (image/video/audio) | `hailuo-h3-max` | Faster multimodal tier; suits source-video variants without discarding the source. |
| Fastest/cheapest H3-family T2V or first/last-frame without generic refs | `h3-max-turbo` | Text and endpoint frames only (no generic reference image/video/audio). |
| Single 2K/4K shot from text or first(/last) frames, native sound, no other refs | `flux-3-video` | Cheapest 2K/4K single shot (5–20s, cheaper per second than Seedance 2.5 at 1080p); no ref images/video/audio. Use `flux-3-max` only at 720p/1080p when explicitly requested. |
| Image-driven 2K/4K video, or 1–15 ref images + optional ref audio | `vidu-q4` | Needs first frame or ref images (no T2V), ≤16s; slow at 2K/4K. |
| xAI one-image animation with native sound | `grok-video-1.5` | Live contract requires exactly one input image. |

## Provider Quirks

- **MiniMax H3 family:** Frame roles and reference roles are separate modes—do not mix unless live guidance permits. Choose H3 Max when its live image/video/audio reference roles fit; H3 Max Turbo supports text and first/last-frame modes, not generic references. A source video needs `reference_video`; `first_frame` alone is not equivalent.
- **Gemini Omni Flash:** Cuts readily—state `single continuous shot` / `no scene cuts` when needed. For edits, state **change only X** and iterate one change per turn.
- **Grok Imagine Video (`grok-video-1.5`):** Attach one input image and describe only the motion/change and desired sound (live contract may lag upstream features).
- **OmniHuman 2.0 — the audio drives the performance:** Only when the user asks for OmniHuman by name (digital humans otherwise go to Wan 3.0). Generate or supply a 4–300s speech/vocal audio track first (pure instrumental is rejected) plus one unobstructed front/three-quarter portrait (image framing = video framing). Optional prompt covers expression/gestures only, never new dialogue; omit duration, ratio, and resolution (720p, length follows audio).
