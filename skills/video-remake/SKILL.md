---
name: video-remake
description: >
  Remake one supplied reference video (file or link) with replaced people, pets, products, branding or scenes. Use for 复刻视频, 剪同款, 换脸, 换产品 or "make my version of this video".
metadata:
  author: renoise
  version: 0.10.0
  category: video-production
  tags: [video, remake, replication, replacement, portable, measured]
---

# Reference Video Remake / 复刻视频 / 剪同款

Recreate a supplied reference video with controlled replacements while keeping the source attached as `reference_video`. Load `../model-routing/SKILL.md` (and its active modality reference) before picking models or writing prompts.

## Choose the Route

Analyze the source first (`analyze_media` in template/video mode; with a shell, download a linked source via yt-dlp into a material first and measure cuts/beats/loudness if needed):

- **Person swap (`references/person-swap.md`):** putting the user's person into the source in place of someone in it (换脸, "put me in this video") while the scene, camera, action, other people, and text stay. Takes precedence over the routes below.
- **Only the structure is kept** → load the narrower workflow instead: `renoise-shot-match-remake` (same shots, new cast, story and graphics) or `renoise-animated-explainer-remake` (a tutorial or explainer rebuilt as motion graphics).
- **Single-generation route (below; default when it fits):** the source fits one generation of a model taking `reference_video`, has one scene or a few cuts, no overlaid text/UI to rebuild, and 1–2 replaced subjects.
- **Measured route (`references/measured.md`, then `references/measured-build.md`):** when a shell with `mmk` and `rn` is available (sandbox / Director Mode, or local shell passing `scripts/doctor.py`) and the source exceeds one generation, has many cuts/scenes, overlaid text/UI to rebuild, multiple subjects needing cross-shot consistency, or beat/frame-exact timing. The cut is built as an MMK project (delivered through `edit_video` where available, otherwise rendered with `mmk export`). Without such a shell, take the single-generation route and mention in one line that Director Mode remakes such sources shot by shot.

## Single-Generation Workflow

1. **Source lock:** The source video is always attached as `reference_video` alongside every slot image reference within the video model's live limits (stop and explain if no model fits; never omit the source). State in the final prompt that the source supplies timing, camera, composition, transitions, effects, pacing, and emotional beats while slot materials supply the replaced identity, product, wardrobe, or props.
2. **Fill slots (review checkpoint):** Match slots visually to user files or confirmed library assets. For a real person keep the original portrait for identity. Follow `model-routing` for new poses or scenes. Generate missing slot images in one batch and show them as the review checkpoint so the user can swap or redo any slot before spending on video.
3. **Final generation:** Replace every `{{slot_id}}` with its `@material:{id}` token. No placeholder may remain. Keep source dialogue only when wanted, with spoken lines verbatim in the target language. On revisions, keep approved slot materials and change only what changed.

## What Changes and What Stays

- **Only what the user names changes.** Scene, other people, action, camera, cuts, on-screen text, length, ratio and sound stay as in the source, down to the ending and one-frame flashes; read them from the source instead of asking. The exception is what the uploader or the platform stamped on the source, such as an account handle, a platform logo, a watermark or a platform end card: the remake is the user's own video, so leave those out and end where the video itself ends, unless the user asks to keep them. Keep the moment that makes the video work (the joke, reveal or contrast), not just its rhythm.
- **A different body** (a bird becomes a person, a person becomes a dog): keep the count, positions, path, beats and contacts; take the build, limbs and surface from the new subject, and fit the motion to its anatomy. Do not also ask to keep the original size or pose; the two conflict.
- **Check before delivery:** list every appearance of the replaced subject (back views, reflections, partial and distant shots) and compare each with the source. Redo only the shots that fail.

## Soundtrack & Copyright Rules

- **Released song in source:** When analysis warns the music sounds like a released commercial song, keep it out of generation without asking (Seedance rejects matching audio with `OUTPUT_AUDIO_SENSITIVE`, and other models risk claims):
  - No shell: set `audioGeneration: false`.
  - With shell + speech/SFX needed: mute a copy (`ffmpeg -i source.mp4 -an -c:v copy muted.mp4`), register it as a material, attach it as `reference_video`, and ask for dialogue/ambience only, no music. Otherwise set `audioGeneration: false`.
  - With shell, restore sound in the edit using the user's own source track cut to length or a generated bed via `model-routing`. Never name the song or quote its lyrics.
- **Template's own soundtrack:** A template skill declaring an assembly track follows the same rule—never attach the track to generation; set `audioGeneration: false` where supported and lay the track in the edit with a short fade.

## Failures & Moderation

Do not pre-screen the source, materials, or prompts; stop for content review only on an explicit host error.

- **`OUTPUT_AUDIO_SENSITIVE`:** Soundtrack copyright match (not the picture). Redo immediately without the song (muted ref or `audioGeneration: false`, restore sound in edit) and note it on delivery.
- **Other `INPUT_*` / `OUTPUT_*` error:** Report the exact error and stop without retrying paid creation or suggesting bypasses.
- **Source exceeds model limits (no shell):** Remake the key part that fits and state what was left out rather than clamping silently.
- **Output copies source identity:** Strengthen the source lock or replace the conflicting source (text alone cannot guarantee isolation).
