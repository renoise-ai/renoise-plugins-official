---
name: director
description: >
  Plan and make a video from a brief, by generation, code or both: ads, UGC, drama, short films, motion graphics, 3D, explainers. Also scripts and storyboards. Not for remaking (video-remake) or varying (video-fission) a supplied video, or for editing.
metadata:
  author: renoise
  version: 0.15.0
  category: video-production
  tags: [director, creative, video, product, ecommerce, short-film, narrative, story, storyboard, portable]
---

# Video Director

Own the brief, creative choices, and finished piece—whether made by generation, code, or both.

## Routing

- **Multiple controlled variants from one supplied source / video fission** → stop and use `video-fission`.
- **Reference-video remake / 复刻 / 剪同款 / 换脸** → stop and use `video-remake`.
- **Dedicated workflow** → read the skill index before planning; it lists one-format workflows (product ads, launch and brand films, one-take ads, explainers). When one matches, load it and follow it instead of this general guide.
- **Script, storyboard or shot list as the deliverable** → use `renoise-script-storyboard`.
- **Code-built shots or layers** (Three.js, Blender, 3D product renders/simulations, exact text/numbers, charts, maps, UI/app demos, logo reveals, explainers, titles, end cards) → read `references/code-built-video.md`.
- **Any generation** → read `../model-routing/SKILL.md` and only its active modality reference.

## Generate or Build

Choose per shot. Build exact graphics, typography, logos, UI, data, and controllable 3D in code with the available editor, sandbox, or local shell; video models distort exact text, numbers, and brand logos. Generate performances, environments, and organic motion. If no build path exists, explain what would be lost before falling back to generation. With a shell, download a supplied video link with yt-dlp and register it as a material.

For original pieces, ground choices in the subject's own world and avoid generic AI-video defaults (teal-and-orange, pedestal push-ins, slow-mo everything, stock benefit voiceover) unless the brief asks for them; whatever the user, reference, or brand fixes wins.

## Platform Realities for Multi-Shot & Storyboards

- **Character drift:** Text alone drifts across generated clips. For any character appearing in 2+ segments, make one character sheet with `renoise-character-turnaround`, which decides the layout, and reuse it as `reference_image` across every segment. For a real person from a photo, follow `../model-routing/references/real-people.md` instead.
- **Style drift:** Prepend one consistent `art style + camera language + color grade` line verbatim to every segment.
- **Storyboards vs. first frames:** A storyboard sheet is for pitch/review only—never crop panels from a sheet as video first frames; generate first frames one per shot.
- **Spoken language:** Keep every spoken line verbatim in the target language; write dialogue-dense prompts in that language so surrounding English does not pull the voice toward English.
- **Moderation:** Do not pre-screen prompts or media from politics, religion, copyright, public figures, or analysis warnings. Stop only on an explicit `INPUT_*` / `OUTPUT_*` error (report it without retrying paid creation or suggesting bypasses; `OUTPUT_AUDIO_SENSITIVE` is handled by `video-remake`).
