# Video Routing (Other Specialists & Named Families)

Use these only when their specific capability is needed or the user names the family—do not route general work here over the primary models in `references/video.md`.

## Decision Order

| Task | Prefer | Why |
|---|---|---|
| Short 720p generation, text rendering, or 3s source-video edit within its narrow live contract | `gemini-omni-flash` | Strong short-form instruction following, multi-shot generation, and conversational editing. |
| H3-family 2K delivery, high-fidelity endpoint control, or focused multimodal references | `hailuo-h3` | Full-quality tier with image/video/audio references; choose when Max's live contract cannot meet the task. |
| Fast H3-family T2V, first/last-frame, or reference-to-video with image/video/audio sources | `hailuo-h3-max` | Faster multimodal tier; suitable for source-video variants without discarding the source. |
| Fastest, lowest-cost H3-family T2V or first/last-frame generation without generic references | `h3-max-turbo` | Supports text and endpoint frames, not reference image/video/audio inputs; use H3 Max or H3 for references. |
| Single 2K/4K shot from text or first(/last) frames, native sound, no other references | `flux-3-video` | Cheapest 2K/4K single shot (5–20s, cheaper per second than Seedance 2.5 at 1080p); no reference images, video, or audio. |
| Kling-family work, 3–30s shots up to 4K with up to 10 ref images and 5 ref videos | `kling-4.0-omni` (any ref); `kling-4.0` (T2V or first/last frames) | Current Kling generation (~Seedance 2.5 price); native audio always on; frames and references do not mix. |
| Image-driven video at 2K/4K, or 1–15 reference images with optional reference audio | `vidu-q4` | Needs a first frame or reference images (no T2V), up to 16s; slow, especially at 2K/4K. |
| xAI one-image animation with native sound | `grok-video-1.5` | Newest Grok video generation; live Renoise contract requires exactly one input image. |

## Tier and Version Notes

- **H3 family:** Full H3 when 2K or higher quality matters; H3 Max when speed/cost matters and its live image/video/audio reference roles fit; H3 Max Turbo supports text and first/last-frame modes, not generic references. A source video needs `reference_video`; `first_frame` alone is not equivalent.
- **FLUX 3:** Use `flux-3-video` for 2K/4K or 9:21; use `flux-3-max` only at 720p/1080p when the user asks for FLUX's higher-quality tier. Do not prefer FLUX 3 over Seedance 2.5 on quality alone.
- **Grok:** Upstream capabilities may outpace Renoise's contract; route only from live roles and limits.
- **Leaderboards:** Task-, resolution-, and audio-filter-specific; treat as volatile evidence, not one aggregate ranking.

## Prompting Styles

### Gemini Omni Flash — conversational generation/editing

- Creation: direct natural-language brief with subject, action, camera, setting, visible text, and audio. Say "single continuous shot" or "no scene cuts" when continuity is needed (Gemini cuts readily). Use natural time phrases or `[0–3s]` blocks.
- Editing: identify the source, say **change only X**, list what stays unchanged, and make one edit per turn when possible.

### MiniMax H3 family — mode-specific audiovisual plan

Frame and reference roles are separate modes—do not mix unless live guidance permits it:
- **Text-to-video:** subject, action over time, camera, setting, light, sound.
- **First frame:** only the motion, camera path, action development, and sound after the opening still.
- **Last frame:** plausible path converging on the ending still.
- **First + last:** continuous transition between states; do not re-describe the stills.
- **Reference mode (H3 / H3 Max):** assign each image/video/audio an explicit job; attach the authorized source video directly when motion/timing matters.

```text
References: each @material:<ID> image/video/audio and its job.
Task summary: target result and what each source contributes.
Preserve: identity, motion, voice, style, or content that carries over.
[Shot 1] Visual action, camera motion, dialogue, and diegetic sound.
[Shot 2 at time] Cut and continuation.
Overall soundscape: ambience, Foley, and non-verbal sound.
Non-diegetic music: instrumentation, tempo, dynamics — or none.
```

Specify camera **type + amplitude + speed** only when needed. Keep dialogue exact, label speakers consistently, and separate in-scene sound from score.

### Grok Imagine Video — animate the change

```text
[subject motion/change], [one camera move], [atmosphere/lighting change].
Sound: specific dialogue/SFX/ambience; no music if unwanted.
```

Attach exactly one input image, front-load one primary action (do not re-describe the static frame), and specify native audio explicitly.

### OmniHuman 2.0 — the audio drives the performance

Only when the user asks for OmniHuman by name; digital humans otherwise go to Wan 3.0.

- Generate or prepare the voice track first (4–300s of speech or vocals; pure instrumental is rejected), usually via `gemini-3.8-flash-tts`, `seed-audio-1.5`, or the user's authorized recording.
- Pass one unobstructed front or three-quarter portrait (image framing = video framing). Optional prompt covers expression, gestures, and subtle camera behavior—never new dialogue. Omit duration, ratio, and resolution (length follows audio; output is 720p).
