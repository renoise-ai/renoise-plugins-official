# Video Routing (Primary)

Use `seedance-2.6-byteplus` or `seedance-2.6-flash` only when the user explicitly requests that version. See `video-specialists.md` for mouth repair, short patches and named families.

| Task | Prefer | Why |
|---|---|---|
| Digital human: presenter, talking portrait or lip-synced song | `happywan` (default) | For this opening use `first_frame` and quote the line. For a supplied recording use `reference_image` + `reference_audio`. Framing can change. Use `wan3.0-video` only for an explicit Wan 3.0 request or continuing an approved Wan 3.0 job. |
| Exact new dialogue or critical names and numbers | Speech first, then picture | Check each spoken line before lip-sync. Repair existing speech via `video-specialists.md`. For ordinary dialogue, keep native sound. |
| Changing a supplied video to replace the person or restage a performance | `happywan` (default), source as `reference_video` | Use the portrait for identity and the clip for movement. This re-renders the shot. Timing and details can change. |
| General video, products, local edits or mixed references | `seedance-2.5-byteplus` or `seedance-2.5-flash` for smaller, faster jobs | Strong continuous camera motion and product detail. Can merge scripted cuts. Edit the source to preserve timing. Use ordinary video reference to borrow movement. |
| Budget 1080p video, timed multi-shot cuts or rhythm remixes | `magi-2` | Write one action per beat. Always generates sound, omit `audioGeneration`. No fixed frames. |
| Anime / 2D cel animation | `kling-4.5-preview` | Standout for anime. Describe key poses, holds and follow-through. For work outside anime it fits requests that name Kling 4.5. |
| Single shots of 31–45s, expressive acting, hand/object interactions, restaging or style transfer | `happywan` | Anchor long takes with a frame or consistent references. HappyWan Prime suits requests that name it. |
| Translate a video's speech into another language (same picture/music/SFX) | `eleven-dubbing-v1` | Pass only the target language code as the prompt. Dubbing keeps the original lip movement. For visible speech, check the dub first and repair affected shots with `eleven-lipsync-v1` when available. |
| Upscale an existing video without changing content | `upscale-video-topaz-starlight-2.7` | Empty prompt. Add interpolation only for smoother motion. |

- HappyWan can be slow, so tell the user before starting. To change the scene use `reference_image`. For exact sound, align the original recording and mute generated speech.
- Check live frame combinations. For a fixed ending use `last_frame` where supported. A reference image alone cannot lock an endpoint.
- For a local edit use an edit-capable channel. “Change only the jacket in @material:101 to navy. Keep the face, hands and timing.” A motion reference alone cannot guarantee a continuation.
