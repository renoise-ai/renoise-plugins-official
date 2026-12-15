---
name: video-fission
description: >
  Create controlled variants from one owner-authorized source video. Use when
  the user explicitly asks for video fission, multiple video variants,
  controlled variations, or several hypotheses from the same clip. Analyze the
  source first, then resolve what should vary before proposing any generation.
metadata:
  author: renoise
  version: 0.4.0
  category: video-production
  tags: [video, fission, variants, experimentation, portable]
---

# Video Fission

Generate a controlled batch of variants from one owner-authorized source video (an attachment, material, task result, or yt-dlp-downloaded link with a shell). Never mix multiple source videos.

1. **Analyze first:** Analyze the source before deciding what varies (subject, setting, action, camera, lighting, pacing, duration, ratio, audio; with a shell, measure duration and cuts). If the user already named a usable axis, proceed without asking; otherwise ask one focused question offering axes the clip supports with a recommendation. Vary **one axis, or at most two**, and default to **4 outputs** (unless the user specifies another count ≥2; do not ask to confirm the default).
2. **Route one model with the source attached:** Use `../model-routing/SKILL.md` to pick a model accepting `reference_video` (e.g. MiniMax H3 Max). Attach the source as every variant's sole `reference_video` and call it `Video 1` in every prompt. Do not replace it with an extracted frame. If the source exceeds the model's duration limit, trim to the key section with a shell and state what was kept (or ask for a shorter clip without a shell).
3. **Lock non-axis dimensions:** Each variant must test a genuinely distinct hypothesis (no cosmetic synonyms) while locking model, source, subject identity, composition, duration, ratio, resolution, audio mode, and dialogue (unless dialogue is the axis; keep spoken lines verbatim in the spoken language, whole prompt in that language when dialogue-dense). Present the variant plan clearly, then submit all variants in **one `create_tasks` call** using the source aspect ratio. On revisions, change only the targeted axis or failed variant.
