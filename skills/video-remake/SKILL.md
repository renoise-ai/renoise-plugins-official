---
name: video-remake
description: >
  Recreate or remix one supplied reference video (a file or a link) with replacement characters,
  products, branding, props, or scenes. Use when the user asks to replicate a
  video, remake a clip, 复刻视频, 剪同款, 换脸, or make a version of a supplied
  video with controlled replacements. The source video must remain attached.
metadata:
  author: renoise
  version: 0.7.0
  category: video-production
  tags: [video, remake, replication, replacement, portable, measured]
---

# Reference Video Remake / 复刻视频 / 剪同款

Fill replacement slots, then make the final generation with the source attached. Read `../model-routing/SKILL.md` before choosing a model or writing prompts (including its reference quality gate and real-people rules).

## Choose the Route

Choose by the source once `analyze_media` has its length, timeline, and on-screen text:

- **Person-swap route** (`references/person-swap.md`): putting the user's person into the source in place of someone in it (换脸, "put me in this video") while the scene, camera, action, other people, and text stay. Takes precedence over the two routes below.
- **Single-generation route** (Phases 1–3 below; default whenever it fits): the whole source fits one generation of a model taking `reference_video`; one continuous scene or a few cuts; no titles/captions/UI to re-typeset; 1–2 replaced subjects.
- **Measured route** (`references/measured.md`, then `references/measured-build.md`): when you have a shell with `rn` (cloud sandbox / Director Mode, or local shell passing `scripts/doctor.py`) AND any of: source longer than one generation; many cuts or scenes; overlaid text/UI/graphics to rebuild; several replaced subjects needing cross-shot consistency; or frame/beat-exact timing. Without such a shell, take the single-generation route and note in one line that Director Mode remakes such sources shot by shot.

With a shell, download a linked source (X, YouTube, TikTok, Douyin, Instagram, Bilibili, etc.) with yt-dlp and save it as a material; ask for the file only when download fails or you have no shell. Your own code works alongside generation wherever it brings the remake closer to the source. Write analysis, plans, and results in the user's language; keep spoken lines verbatim in the spoken language.

## Source Policy

The source video is always attached to the final generation as `reference_video`. Pick a video model whose live capabilities take the source together with every slot image reference within its count, duration, and role limits; if none can, stop and explain—never drop the source. State in the prompt that the source supplies timing, camera motion, composition, transitions, effects, pacing, and emotional beats, while slot materials supply identity, product, wardrobe, props, and replaced content.

## Phase 1 — Analyze and Plan

Run `analyze_media` in template/video mode on the source (with a shell, also measure exact cuts, beats, durations, loudness, and close frames). Without either, stop.

Keep the plan in the conversation with factual analysis, a model-neutral prompt with `{{slot_id}}` placeholders, every replaceable slot, and inferred warnings:

```json
{
  "source": { "materialId": null },
  "videoModel": null,
  "imageModel": null,
  "prompt": "template containing {{slot_id}} placeholders",
  "slots": [
    { "id": "subject_1", "type": "character", "description": "replacement lead", "prompt": "English reference-image prompt", "source": "user|library|generated|missing", "materialId": null, "taskId": null }
  ],
  "videoTaskId": null
}
```

## Phase 2 — Fill the Slots

Fill each slot in order: clearly matching user material; user-confirmed library material; generated image from the slot prompt. Never match by filename alone; ask only when mapping is truly ambiguous. Apply `model-routing`'s reference quality gate (clean products/props/places via crop or image model; **never** redraw a real person's face—crop with code and attach the user's own photos, or ask for clearer ones).

Show the plan (source summary, slots and sources, models, slot-image estimate), generate missing slots in one round, and show the slot images as the **review checkpoint** so the user can swap or regenerate any slot before video generation.

## Phase 3 — Final Generation and Sound

Replace every `{{slot_id}}` with its `@material:{id}` token. No placeholder may remain. attach the source as `reference_video` and every slot as `reference_image`, verify live limits, and add the source lock. Keep source dialogue only when wanted. Show final prompt, mapping, parameters, and estimate, then generate.

**Released song in the source:** when analysis warns the music sounds like a released commercial song, keep it out of generation without asking (Seedance fails matching tracks with `OUTPUT_AUDIO_SENSITIVE`, and other models risk copyright claims):
- No shell: set `audioGeneration: false` (silent output).
- With shell + speech/SFX needed: mute a copy (`ffmpeg -i source.mp4 -an -c:v copy muted.mp4`), upload as material, attach as `reference_video`, and ask for dialogue/ambience only, no music. Otherwise set `audioGeneration: false`.
- With shell, restore sound in the edit: the user's own source track cut to length, or a new music bed via `model-routing`, mixed under speech. Never name the song or quote its lyrics.

**Template's own soundtrack:** a template skill naming an original assembly track follows the same rule—never attach the track to generation; set `audioGeneration: false` where supported and lay the track in the edit with a short fade (without a shell, deliver model sound and note the track could not be added).

Deliver with source/slot mapping and one line on anything settled automatically. On revisions, keep approved slot materials and change only the named dimension.

## Failure Rules

Do not pre-screen the source, materials, or prompts; stop for content review only on an explicit host error.

| Failure | Action |
|---|---|
| No analysis and no shell | Stop and explain. |
| No model takes source video + slot images | Stop; never omit source or invent roles. |
| Source exceeds model limits | Take measured route with a shell; otherwise remake the key part that fits and state what was left out. Never clamp silently. |
| Slot image fails | Keep others; redo only that slot. |
| `OUTPUT_AUDIO_SENSITIVE` | Soundtrack matched a released recording (not the picture). Redo immediately without the song (muted ref or `audioGeneration: false`, restore sound in edit); mention on delivery. |
| Other `INPUT_*` / `OUTPUT_*` error | Report exact error and stop; do not retry paid create or suggest bypasses. |
| Output copies source identity | Strengthen source lock or replace conflicting source; never claim text guarantees isolation. |
