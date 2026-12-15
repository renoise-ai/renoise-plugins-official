# Video Routing (Primary)

Use the most specific row that fits; a general row is the fallback. For secondary specialists (Gemini Omni Flash, MiniMax H3, FLUX 3, Vidu Q4, Grok Video, OmniHuman 2.0), read `references/video-specialists.md`. For a real person from a user photo, also read `references/real-people.md`.

## Primary Routing

| Task | Prefer | Why |
|---|---|---|
| Putting the user's person into a reference video (face/person-swap template, or `video-remake` person swap) | `seedance-2.5-flash` at 720p | Likeness needs pixels: 480p loses features through turns; 720p keeps them. Flash takes the same edit/ref roles well below full 720p cost and overrides a template's 480p. Use `seedance-2.5-byteplus` for 1080p or higher ref counts; keep Unlimited when allowance covers it. |
| Source-video edits, forward/backward extension, 4K delivery, lip-sync dialogue, product templates, quiet ambient scenes, heavy mixed references, or general fallback | `seedance-2.5-byteplus` (`seedance-2.5-flash` for faster, cheaper 480p–720p) | Highest ref limits and usable-shot rate. Use `seedance-2.5-flash` when 1080p/4K and large ref counts aren't needed—including budget 480p–720p shots needing first/last frames or silent output (`audioGeneration: false`), which MAGI-2 cannot do. |
| Budget 1080p video, text-to-video, beat-synced multi-shot cuts, or rhythm-driven remix templates (no endpoint frames, lip-sync, strict cross-cut continuity, silent output, or video edit) | `magi-2` | 1080p at ~1/6 Seedance 2.5 price (~3 min median), hits every beat of long/multi-shot scripts. 4–30s, audio always on (omit `audioGeneration`), ≤10 images + 5 videos + 5 audio (ref audio needs an image/video beside it); no endpoint frames. |
| Anime / 2D cel animation shots (text-to-video or first/last frames, no multi-reference inputs) | `kling-4.5-preview` | Standout specifically for anime (3–45s, 480p/1080p); **only** route anime here—never pick it unprompted for live-action, 3D, or general video. Takes text or first/last frames only (no ref image/video/audio; route multi-ref anime continuity, lip-sync, or edits to Seedance 2.5 or HappyWan). |
| Single shots of 31–45s, fine hand/object physics, big expressive acting, ref-video style transfer, or quality-first ref-image / endpoint-frame shots | `happywan` | Strong on faces, hands, physics, expressions, style transfer, endpoint frames, and 2–45s takes (≤70 materials). Tell the user it takes ~10 minutes before starting. Never pick HappyWan Prime unless named. |
| Digital human: a person talking or singing to camera (talking head, presenter, dubbed avatar, lip-synced song) | `wan3.0-video`, through the `ai-avatar` skill | Takes ≤30s joined in order; for a given voice, each take gets ≤15s reference audio to lip-sync to while hands/camera follow the prompt. Outside digital humans, use `wan3.0-video` (or Prime) only when the user asks for Wan by name. `omnihuman-2.0` only when named. |
| Translate a video's speech into another language (same picture/music/SFX) | `eleven-dubbing-v1` | Dubs 1–300s into same-length mp4; does not re-time lips—for on-camera lip-sync, generate TTS and drive `wan3.0-video`. |
| Upscale an existing video without changing content | `upscale-video-topaz-starlight-2.6` | Dedicated upscaler (replaces 2.5): 1080p/4K from 1–150s source, optional sharpness and 30/60 fps interpolation. |

## Primary Video Prompting Styles

### Seedance 2.5 — multimodal director brief

```text
References:
- @material:<ID>: subject identity
- @material:<ID>: location/style
- @material:<ID>: motion/camera/voice

Shot 1: framing, subject action, camera move, environment, sound/dialogue.
Shot 2: ...
Continuity: traits and objects that must remain unchanged.
Constraints: no subtitles/logo/watermark unless requested.
```

- Start with the intended result, map every reference to its job, then use non-overlapping timestamp ranges or numbered shots with continuity notes.
- Use a few stable identity traits (not a biography), one clear camera behavior per beat, physical action details (body part, speed, force, consequence), externalized emotion, and explicit dialogue/sound.
- For a source-video edit, name the source, the change, its time range if relevant, and what stays unchanged. For extension, state forward/backward direction and visual/motion/audio continuity across the boundary.

### Kling 4.5 Preview — anime specialist only

Use only for anime / 2D animation (or when the user names Kling 4.5); outside anime, route to Seedance 2.5, MAGI-2, or HappyWan instead.

- Modes: text-to-video, `first_frame`, `last_frame` alone, or `first_frame` + `last_frame` (3–45s, 480p or 1080p—pass `1080p` explicitly when needed since omitted resolution defaults to 480p). No `reference_image`, `reference_video`, or `reference_audio`.
- Omit ratio in frame mode (follows the frame) and omit `audioGeneration` (no audio toggle; passing it fails).

### HappyWan — concrete blocking with clean references

Tell the user it takes about 10 minutes before starting. Never pick HappyWan Prime unless the user names it.

- Clean, consistent refs (same outfit/props); write `@material:<ID>` mentions. Frame mode (first, first+last, or last alone; omit ratio) or reference mode (≤50 images, 10 videos, 10 audio), never both.
- Concrete time-coded beats; state where handled props end up. Avoid quiet scenes (adds music), long text-only shots (drifts), lip-sync, and video editing/extension.

### Wan 3.0 — digital human or by name only

Use only for digital-human lip-sync (`ai-avatar`) or when the user asks for Wan by name; never pick Wan 3.0 or Wan 3.0 Prime unprompted.

```text
[subject and action], [setting], [one camera move], [lighting/style].
References: @material:<ID> identity / @material:<ID> motion / @material:<ID> sound.
Audio: dialogue, effects, or ambience — or no audio.
```

- One brief shot or short causal sequence per job (no multi-beat narratives, edits, extensions, or replacements). Use `@material:<ID>` mentions; choose frame mode (first, or first+last; last alone is rejected) or reference mode, never both.
- For voice lip-sync, pass one piece of at most 15s as reference audio and say the person lip-syncs to it word for word; cut longer tracks at pauses into one take per piece.

### MAGI-2 — beat-synced timeline, describe each reference in words

```text
[subject and action], [setting], [camera], [lighting/style].
References: the woman in @material:<ID>, the dance in @material:<ID>, the beat of @material:<ID>.
Sound: dialogue, effects, ambience, or music it should make.
```

- Strong on shot-by-shot / beat-synced text scripts; avoid for lip-sync, strict cross-cut person/product continuity, silent clips, or source-video edits.
- The system strips `@` and keeps only the material name, so describe in words what each material is and does; never write `Image1` or `Video1`.
- Omit `audioGeneration` (audio is always on) and describe desired sound. No endpoint frames: pass an opening still as a reference image and say it is the opening shot. Reference videos/audio are 2–30s each and ≤30s combined (trim with code first). Prompt may be empty when references carry the brief, up to 15,000 chars.

### Topaz Starlight — no creative prompt

Pass only the source as `reference_video` and omit `duration` (billed per source frame). Optional `sharpness` 1–5 (default 5) and `outputFps` 30 or 60 (never below source; within ~2 fps counts as same rate). `upscale-video-topaz-starlight-2.5` stays callable by name for API clients only; do not choose it.

### ElevenLabs Dubbing — only the target language

Pass the source video as `reference_video` and only the target language code as the prompt (one of live `targetLanguages`, e.g. `es`, `ja`, `zh`); omit duration, ratio, and resolution. One language per task; dub only authorized video.
