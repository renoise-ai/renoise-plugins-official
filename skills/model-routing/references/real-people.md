# Real people from a photo

Inspect the original at delivery scale. Identify the intended person, the requested change and which framing, clothing and surroundings to keep.

- **Animate this photo.** Preserve the original as `first_frame` where supported. Describe motion, gaze, camera and any spoken line. Avoid a generated intermediate or a crop that changes the requested framing. For a supplied track, check the separate lip-sync route in `references/video.md`.
- **Recompose.** For a new image with a real person re-posed, re-dressed, swapped into another person's place or placed in a new scene or template, use `nano-banana-3` unless a named model or approved plan takes precedence. A background change can start from the approved image in `seedream-5-5`. For a requested turnaround, specify the views with `gpt-image-2.6-sunburst`.
- **Show identity through the reference.** “Keep the person in @material:101 recognizable, including their age, build and natural skin texture. Seat them by the window in @material:102 with soft daylight from the left.” Avoid invented features, beauty filters and long lists of prohibitions. For a video swap specify whether to keep the source outfit.
- **Use a crop only when helpful.** If the person is small in a group, isolate them in a copy with an ordinary crop. Keep the full image for framing if the mode supports both. If the face is unreadable, ask for a clearer view. More output pixels cannot restore missing identity.
- **Verify against the original.** Check the face at the beginning, on turns, after occlusions and near the end. Check labels, clothing, other people and the final mix when requested. Report drift or missing evidence explicitly. Follow the user's approval and repair limits before spending again.
