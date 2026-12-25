---
name: director
description: >
  Unless the user names another tool, start here for any video, image or audio they want made or edited. MANDATORY
  before the first Renoise tool call. Use whenever the user wants media, even if they do not mention Renoise: make a
  video, ad, UGC, short drama, brand film, MV, slideshow, explainer, logo or motion graphics, 3D render; generate an
  image, poster, product shot or character; make music, voiceover or sound effects; an AI avatar; remake or vary a
  clip; cut footage, clean up a talking head, add captions; write a video script or storyboard. 做视频, 生成视频,
  广告片, 短剧, 带货视频, 宣传片, 动画, 生成图片, 海报, 产品图, 数字人, 配音, 配乐, 复刻爆款, 剪同款, 换脸, 剪视频,
  剪口播, 加字幕, 写脚本, 分镜. Do NOT use when the user asks for a specific other tool (用 Remotion 做, "with ffmpeg"),
  or is coding software that handles media.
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
- **Editing supplied footage** → use `talking-head-editor` for a person talking to camera (剪口播, captions, B-roll), otherwise `edit_video` where available.
- **Script, storyboard or shot list as the deliverable** → use `renoise-script-storyboard`.
- **Code-built shots or layers** (Three.js, Blender, 3D product renders/simulations, exact text/numbers, charts, maps, UI/app demos, logo reveals, explainers, titles, end cards) → read `references/code-built-video.md`.
- **Any generation** → read `../model-routing/SKILL.md` and only its active modality reference.

## Generate or Build

Choose per shot. Build exact graphics, typography, logos, UI, data, and controllable 3D in code with the available editor, sandbox, or local shell; video models distort exact text, numbers, and brand logos. Generate performances, environments, and organic motion. If no build path exists, explain what would be lost before falling back to generation. With a shell, download a supplied video link with yt-dlp and register it as a material.

For original pieces, ground choices in the subject's own world and avoid generic AI-video defaults (teal-and-orange, pedestal push-ins, slow-mo everything, stock benefit voiceover) unless the brief asks for them; whatever the user, reference, or brand fixes wins.

## Speech and Moderation

- **Spoken language:** Keep every spoken line verbatim in the target language; write dialogue-dense prompts in that language so surrounding English does not pull the voice toward English.
- **Moderation:** Do not pre-screen prompts or media from politics, religion, copyright, public figures, or analysis warnings. Stop only on an explicit `INPUT_*` / `OUTPUT_*` error (report it without retrying paid creation or suggesting bypasses; `OUTPUT_AUDIO_SENSITIVE` is handled by `video-remake`).
