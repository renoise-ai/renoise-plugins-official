# Video Routing (Primary)

Keep the user's named model or approved plan. Use `seedance-2.6-byteplus` or `seedance-2.6-flash` only when the user explicitly requests that version. See `references/real-people.md` for likeness. Check `references/video-specialists.md` for mouth repair, short patches, combined opening and subject cues, image-driven ads, H3, FLUX, Vidu, PixVerse, Muse and OmniHuman.

## Same input, different goals

| What must stay | Mode | Tradeoff |
|---|---|---|
| This photo as the opening | `first_frame`. Direct motion and camera. For native dialogue quote the line, e.g. “她抬眼，轻声说‘明天见’。” | The model chooses the voice. |
| This person in a different scene | `reference_image`. Describe the new scene and light. | Framing can change. Check the face after turns. |
| This recording and speaker | HappyWan `reference_image` + `reference_audio`. Tie gestures to pauses. | Framing can change. To keep the original sound, align the recording in the edit and mute duplicate speech. |
| An approved final pose | `last_frame`. Check whether it needs a first frame. | With both endpoints, match scale and perspective to avoid distortion. |
| Just the gesture or camera move | Use a motion reference for a new take. “Borrow the camera arc from @material:101. Follow a red bike through a forest.” | The scene may change. Some models treat every video as an edit. |
| The original take except one detail | Source edit. “Change only the jacket in @material:101 to navy. Keep the face, hands, camera and timing.” | The original face may survive a swap. Composite exact labels separately. |
| The shot continuing past a boundary | Native extension where advertised. State direction and the next action. | Check what the output includes before joining. A last-frame continuation loses motion context and needs approval. |

## Choose a model

| Task | Prefer | Why |
|---|---|---|
| Digital human: presenter, talking portrait or lip-synced song | `happywan` (default) | Choose the frame or recording route above. Use `wan3.0-video` only for an explicit Wan 3.0 request or continuing an approved Wan 3.0 job. |
| Exact new dialogue or critical names and numbers | Speech first, then picture | Check each spoken line before lip-sync. Repair existing speech via `video-specialists.md`. For ordinary dialogue, keep native sound. |
| Changing a supplied video to replace the person or restage a performance | `happywan` (default), source as `reference_video` | Edit for timing. For likeness, restage with the portrait for identity and the clip for motion. |
| General video, products, local edits or mixed references | `seedance-2.5-byteplus` or `seedance-2.5-flash` for smaller, faster jobs | Continuous camera motion and product detail. Can merge scripted cuts. Use the full model for larger reference sets. |
| Budget 1080p video, timed multi-shot cuts or rhythm remixes | `magi-2` | Write one action per beat. Unsuitable for silence or an exact opening. |
| Anime / 2D cel animation | `kling-4.5-preview` | Standout for anime. Describe key poses, holds and follow-through. For work outside anime it fits requests that name Kling 4.5. |
| Single shots of 31–45s, expressive acting, hand/object interactions, restaging or style transfer | `happywan` | Anchor long takes with a frame or consistent references. State where handled props end up. HappyWan Prime suits requests that name it. |
| Translate a video's speech into another language (same picture/music/SFX) | `eleven-dubbing-v1` | Translates the soundtrack and keeps the original lip movement. For visible speech, check the dub first and repair affected shots with `eleven-lipsync-v1` when available. |
| Upscale an existing video without changing content | `upscale-video-topaz-starlight-2.7` | Preserve the take. Add interpolation only for smoother motion. |

## Exceptions that affect the choice

- **HappyWan** can be slow, so tell the user before starting. For an edit, `duration: -1` applies only if advertised. For native continuation use `extendVideo: true` only where advertised. One-direction extension returns the added segment. Extending both ends returns the full clip.
- **Seedance** works well with continuous action and non-overlapping beats. Use a fixed ratio and positive duration to borrow movement. For an edit, follow the selected channel's instructions. Do not promise native extension.
- **MAGI-2** follows beat lists. Describe each input in words. It always adds sound, so omit `audioGeneration`. An image suggests a composition and cannot pin the first frame.
- **Topaz** takes a source video and an empty prompt. Check fine edges and moving faces.
- **Dubbing** takes only the target language code as the prompt. Check names, numbers and speaker assignment before lip repair.
