# Person Swap (the edit route of `video-remake`)

Replace someone in the source video with the user's person while the scene, camera, action, other people, and text stay. Skips slot images and `{{slot_id}}` prompts: the source and user photos go straight into one video edit. Also read `../../model-routing/references/real-people.md`.

## Model and Form

Pick, via `model-routing`, a video model whose live guidance edits a source video (today the Seedance 2.5 family; `seedance-2.5-flash` at 720p by default) and submit in its **edit form** (not as a new generation taking the source as reference) so output follows the source's length, framing, and timing.

- If the source exceeds the edit form's length range, take the measured route where you have a shell; otherwise edit the part that fits and state what was left out.
- If instructions rule out every model with an edit form for this source, fall back to `SKILL.md`'s single-generation route.

## Identity

Attach the user's own photos of that person—the clearest frontal photo first, cropped with code (head and shoulders) when the face is small. **Never** redraw the person with an image model first (no slot image, generated first frame, or keyframe): every redraw moves the face away from the photo.

## Prompt

Short and positive, in English. Do not re-tell the source's action shot by shot (that turns the edit into a new video), and do not describe the face in words: the photos are its only authority.

```text
Video edit of @material:<source>. Keep this clip exactly as it is: the same shots and cuts, camera moves, framing, setting, other people, props, lighting, on-screen text, pacing and timing.
@material:<photo 1> @material:<photo 2> show <name>, who replaces <the person as seen in the source, e.g. the woman in the cream puffer jacket>.
Replace that person completely with <name> from @material:<photo 1> in every appearance, including turns, profile views, occlusion and motion blur. <Name>'s complete look comes from the photos: face, hair, skin, build, clothes, footwear and worn accessories. Keep only the original performance, expressions, pose, blocking and timing. The original person must never appear in any frame.
Everything else stays exactly the same.
```

- **The photos own the whole look** (face, hair, clothes, shoes): keeping the replaced person's outfit lets the original face bleed through. Never list their clothes under what stays, and describe the replaced person only enough to pick them out. Keep the source outfit only when the user asks or the photos show no clothes, writing `<name> wears <the outfit>` after the complete-look sentence. Held props and setting stay.
- For two people, write one replacement sentence each and add that the two must not merge or swap.

## Sound, Long Sources, and Check

- **Sound:** Follow `SKILL.md` Phase 3 (model sound by default; released-song rule when warned).
- **Long or busy source:** Edit the whole source in one task when it fits. If specific shots lose the face (original bleeds through or drifts on fast turns), redo only those shots: with a shell, cut the source at its own cuts, edit each failing clip with the same photos and prompt in one `create_tasks` call, retime to clip length, and join in source order.
- **Check:** Inspect stills where the face is large and frames where the person turns beside the user's photo before delivering. If the face does not read as them, inspect the photos first (small, side-on, filtered, or single photo is the usual cause), ask for clearer multi-angle photos, and redo the edit—never switch to a new generation or redraw the photo.
