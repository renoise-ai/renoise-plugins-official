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

This workflow fills replacement slots, then makes the final generation with the source attached.

## Choose the Route

Choose by the source, once the media analysis (Phase 1) has its length, timeline and on-screen text. The route is about
the task; a shell only makes the measured route possible.

- **Person-swap route** (Person Swap below) when the change is putting the user's person into the source in place of
  someone in it (换脸, "put me in this video") and the rest of the source stays: its scene, camera, action, other people
  and text. It edits the source instead of making a new video from it, so the plate stays and the face comes straight
  from the user's photos. It takes precedence over the two routes below; when the scene, story or other subjects change
  too, use those.
- **Single-generation route** (the phases below: one generation with the whole source as reference) when all of these
  hold: the whole source fits one generation of a model that takes it as reference video; it is one continuous scene or
  a few cuts the model makes in one call; no titles, captions, UI or graphics have to be set again; and one or two
  subjects are replaced. It is faster and cheaper, so it is the default whenever it fits.
- **Measured route** (`references/measured.md`) when any of these holds and you have a shell with `rn` (renoise-kit) and
  `mmk` (Multimedia Kit), that is the cloud sandbox (the `sandbox` tool, Director Mode) or a local shell where this skill's `scripts/doctor.py`
  passes:
  - the source is longer than one generation;
  - it has many cuts or several scenes;
  - text, UI or graphics over the picture have to be set again;
  - several replaced subjects must stay the same person or product across shots;
  - the user asks for the source's exact timing (cuts on the beat, frame-exact).

  It measures the source shot by shot, opens every generated shot on an approved keyframe, generates in units that each
  carry their own source clip, and puts the pieces back on the source's timeline as an MMK project, checked against the
  source. Where `edit_video` is among your tools, that cut reaches the user as an edit project through `edit_video`, not
  as a rendered file. It takes longer and costs more, so use it only for what the single generation would visibly get wrong.
- Without such a shell, take the single-generation route for every source. When the measured route would have suited
  it, say in one line that the sandbox (Director Mode) remakes such sources shot by shot.
- When it is borderline, take the single-generation route, and switch only if its result misses what the list names.

## Before You Start

Read `../model-routing/SKILL.md` before choosing a model or writing prompts. With a shell (the host's own or the cloud sandbox), your own code (editing, compositing, motion graphics, music) works alongside generation; use it wherever it brings the remake closer to the source.

**A linked source.** When the source is a link (X, YouTube, TikTok, Douyin, Instagram, Bilibili and other video pages) and you have a shell, download it with yt-dlp, save it as a material, and use that material from then on. Ask the user to upload the file only when the download fails or you have no shell.

Write analysis, plans and results in the user's language. Retained or replacement speech keeps the requested or safely inferable spoken language, every line verbatim.

## Source Policy

The source video is always attached to the final generation as reference video. Choose a video model whose live capabilities take the source as reference video together with every image reference the slots need, within its counts, duration and role combinations. If none can, stop and explain; never drop the source.

The final prompt states that the source supplies timing, camera motion, composition, transitions, effects, pacing and emotional beats, and that the slot materials supply identity, product, wardrobe, props and other replaced content. This reduces accidental copying but is not a guarantee.

## Phase 1 — Analyze and Plan

Run `analyze_media` in template/video mode on the source: it watches and listens, so it carries content, dialogue, music and mood. With a shell, also inspect the source yourself: exact cuts, beats, durations and loudness, and close frames of transitions, typography and grading. Without either, stop.

The plan holds the factual analysis (summary, timeline, composition, style, subjects, audio), a model-neutral prompt with `{{slot_id}}` placeholders, every replaceable slot with a reference-image prompt, and warnings for what is inferred. Keep it in the conversation:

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

Fill each slot, in this order: the user's material that clearly matches it; a library material the user confirms; an image generated from the slot prompt. Never let a filename alone choose a character or product. Ask only when a mapping is truly ambiguous. A user photo that is blurry, dark, compressed, watermarked, a screenshot, or shows the subject small or covered gets copied into the remake with its flaws: keep the photo for who or what it shows, and say in one sentence what you do about it. A product, prop or place may get a clean slot image generated from it (crop to the subject, even light, plain background). A person who must look like their photo never does: every redraw by an image model moves the face away from the photo, so crop the photo with code (head and shoulders, at its own resolution) and attach the user's own photos, and when they are too poor to recognize the face, ask for a clearer one. This is about image quality, not a content pre-screen.

Show the plan with the source summary, each slot and where it comes from, the chosen models and the cost of the slot images, then generate the missing slots in one round. Show the slot images: this is the remake's review checkpoint, where the user can replace or regenerate any slot before the video is made.

## Phase 3 — Final Generation

Replace every `{{slot_id}}` with its slot's `@material:{id}` token, attach the source as reference video and every slot as an image reference, check the combined counts and roles against the model's live limits, and add the source lock above. Keep the source's dialogue only when the user wants it. Plan the sound as below. No placeholder may remain. Show the final prompt, the source and slot mapping, the parameters and the estimate, then generate.

**A released song in the source.** When the analysis warns that the source's music sounds like a released commercial song, keep that song out of the generation; this is your call, not a question for the user:

- Seedance models check generated audio against released recordings and fail the task when it matches (`OUTPUT_AUDIO_SENSITIVE`, after minutes of waiting; the credits come back). With a Seedance model, never let the song into the generated audio.
- Without a shell, set `audioGeneration` false; the result is silent.
- With a shell, when the piece needs dialogue or sound: mute a copy of the source (`ffmpeg -i source.mp4 -an -c:v copy muted.mp4`), save it as a material and attach that as the reference video in place of the source, and ask for dialogue and ambient sound only, no music. When it does not, set `audioGeneration` false.
- With a shell, put the sound back in the edit: the source's own track cut to the result's length (it is their source), or a music bed from `model-routing`'s music route when the user asked for new music, mixed under the generated speech.
- Never name the song or quote its lyrics in a prompt.
- Other models do not check, but a result that imitates the song can still be claimed or muted when it is posted; take the same route unless the user asked for the generated sound.

**A template's own soundtrack.** Otherwise the result keeps the sound the model makes with it. A template Skill that names its film's original track (a material it marks for assembly) follows the rules above with that track as the source's own track: it is never attached to the generation, and with a shell it goes over the finished picture in the edit, cut to the picture's length with a short fade. Set `audioGeneration` false for such a template where the model has the switch; a model without one still makes sound, which the track replaces in the edit. Without a shell, deliver the model's own sound and say the original track could not be added.

Deliver the result with the source and slot mapping, and one line on anything you settled on your own (the song kept out and how the sound was put back, a redo, a part left out). For revisions, keep the approved slot materials and change only the named dimension unless the user replaces an asset.

## Person Swap

The route for replacing someone in the source with the user's person while everything else stays. It skips the slot
images and the `{{slot_id}}` prompt: the source and the user's photos go straight into one edit.

- **Model and form.** Pick, through `model-routing`, a video model whose live guidance offers editing a source video
  (today the Seedance 2.5 family), and submit in its edit form, not as a new generation that takes the source as a
  reference: the output follows the source's length, framing and timing, and only the person is redrawn. A source
  outside the edit form's length range takes the measured route where you have a shell; otherwise edit the part that
  fits and say what was left out. When your instructions rule out every model with an edit form for this source, take
  the single-generation route instead.
- **Identity.** Attach the user's own photos of that person, the clearest frontal one first, cropped with code when the
  face is small. Never redraw the person with an image model first: no slot image, no generated first frame, no keyframe
  for them. Each redraw moves the face further from the photo.
- **Prompt.** Short and positive, in English. Do not re-tell the source's action shot by shot (that turns the edit into a
  new video), and do not describe the face in words: the photos are its only authority. Fill this in:

  ```text
  Video edit of @material:<source>. Keep this clip exactly as it is: the same shots and cuts, camera moves, framing, setting, other people, props, lighting, on-screen text, pacing and timing.
  @material:<photo 1> @material:<photo 2> show <name>, who replaces <the person as seen in the source, e.g. the woman in the cream puffer jacket>.
  Replace that person completely with <name> from @material:<photo 1> in every appearance, including turns, profile views, occlusion and motion blur. <Name>'s complete look comes from the photos: face, hair, skin, build, clothes, footwear and worn accessories. Keep only the original performance, expressions, pose, blocking and timing. The original person must never appear in any frame.
  Everything else stays exactly the same.
  ```

  The photos own the whole person, clothes included, as in a face swap: the replaced person's own clothes, shoes and
  hair are theirs, and keeping them keeps that person, whose face then shows through. Never list them among what stays
  the same, and do not describe the replaced person beyond the few words that pick them out. Keep their outfit only
  when the user asks for it or the photos show no clothes, and then write it as "<name> wears <the outfit>", after the
  complete-look sentence. Held props and the setting are not the person's and stay. Do not describe the face in words.
  For two people, one replacement sentence each, and add that the two must not merge or swap.
- **Sound.** As in Phase 3: the model's own sound by default, and the released-song rule when the analysis warns of one.
- **A long or busy source.** Edit the whole source in one task when it fits the edit form. When the result loses the face
  in some shots (the original person shows through, or the face drifts in a fast turn), redo only those shots: with a
  shell, cut the source at its own cuts into clips the edit form accepts, edit each with the same photos and prompt in
  one `create_tasks` call, retime each result to its clip's length and join them in source order.
- **Check** stills where the face is large, beside the user's photo, and the frames where the person turns, before you
  deliver. A face that is not theirs is fixed or reported, never delivered as a likeness.

## Failure Rules

When something fails, work around it yourself and keep going; stop for the user only where the table says so, and then say what you tried. Do not pre-screen the source, replacement materials or prompts. Continue normally unless a tool returns an explicit content-review error.

| Failure | Action |
|---|---|
| No analysis and no shell | Stop and explain. |
| No model takes the source video with the slot images | Stop; never omit the source or invent roles. |
| Source exceeds the model's limits | Take the measured route where you have a shell; otherwise remake the part that fits one generation (the part that carries the idea) and say what was left out. Never clamp it silently. |
| A slot image fails | Keep the others and redo only that slot. |
| `OUTPUT_AUDIO_SENSITIVE` | The generated soundtrack matched a released recording; it is not about the picture. Redo it yourself right away without the song, as above (muted reference or `audioGeneration` false, sound put back in the edit); do not stop to ask. Mention it when you deliver. |
| Other `INPUT_*` / `OUTPUT_*` content-review error | Report the actual error and stop; do not retry the paid create or suggest bypasses. |
| Output copies the source identity | Strengthen the source lock or replace the conflicting source; never claim text guarantees isolation. |
| A person swap's face does not look like the user | Check the photos first: a small, side-on, filtered or single photo is the usual cause, so ask for clearer ones (several angles). Then redo the edit with them. Do not switch to a new generation or redraw the photo to fix a likeness. |
