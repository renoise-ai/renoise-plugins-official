# Video Routing (Primary)

Use `seedance-2.6-byteplus` or `seedance-2.6-flash` only when the user explicitly requests that version. See `video-specialists.md` for repairs and named families.

| Task | Prefer | Prompt direction |
|---|---|---|
| Digital human: presenter, talking portrait or lip-synced song | `happywan` (default) | With `first_frame`, direct the performance. “镜头固定。她抬眼，轻声说‘明天见’，停半拍再笑。” For recorded speech, pair `reference_image` + `reference_audio`. Framing can change. Use `wan3.0-video` only for an explicit Wan 3.0 request or continuing an approved Wan 3.0 job. |
| Continuous take beyond HappyWan’s audio limit | `omnihuman-2.0` | One portrait and a finished vocal track. Keep the mouth visible. |
| Exact new dialogue or critical names and numbers | Speech first, then picture | Verify words first. Tie gestures to pauses in the track. For ordinary dialogue, quote the line and use native sound. |
| Changing a supplied video to replace the person or restage a performance | `happywan` (default), source as `reference_video` | Assign the portrait to identity and the clip to movement. Specify whose clothes and gestures to keep. Timing may drift. |
| General video, products, local edits or mixed references | `seedance-2.5-byteplus` or `seedance-2.5-flash` for smaller, faster jobs | Link motion and camera. “镜头跟着向右滑动的瓶子平移。瓶子停稳，焦点落在标签上。” Use a clip for movement or edit it to keep timing. Scripted cuts can merge. |
| Budget 1080p video, timed multi-shot cuts or rhythm remixes | `magi-2` | Time each cut to an action or sound. No fixed frames. Sound is always on. Omit `audioGeneration`. |
| Anime / 2D cel animation | `kling-4.5-preview` | Standout for anime. “落地屈膝，定住，围巾随后落下。” For work outside anime it fits requests that name Kling 4.5. |
| Single shots of 31–45s, expressive acting, hand/object interactions, restaging or style transfer | `happywan` | Specify contact and release. “手松开杯柄，杯子留在碟上。” HappyWan Prime suits requests that name it. |
| Translate dialogue in a video | `eleven-dubbing-v1` | Pass only the target language code as the prompt. Dubbing keeps the original lip movement. Check the dub before you repair affected shots with `eleven-lipsync-v1` when available. |
| Upscale existing footage | `upscale-video-topaz-starlight-2.7` | Empty prompt. Interpolate only if requested. |

- HappyWan can be slow, so tell the user before starting. To change the scene use `reference_image`. For exact sound, align the original recording and mute generated speech.
- With a supplied opening, describe what moves. With `last_frame` describe how the motion lands. A reference image alone cannot fix the ending.
- Limit edits to the requested time and area. “From 2–4s in @material:101 turn the jacket navy. Keep the face, hands and pan.”
