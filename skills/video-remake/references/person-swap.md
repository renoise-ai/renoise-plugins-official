# Person Swap (edit route of `video-remake`)

Replace one (or two) people in the source video with the user's person (and, when asked, their voice) while keeping scene, camera, action, other people, and on-screen text unchanged. Skips slot images and `{{slot_id}}` templates—goes straight into a video edit. Also load `model-routing` (`references/real-people.md`).

- **Model & form:** `happywan` at 720p by default (via `model-routing`): attach the source as `reference_video`, set `duration` to the source length and the ratio to the source ratio, so the output matches its length, framing and timing. `seedance-2.5-flash` in its **edit form** suits a swap that must keep the source pixel-exact or finish fast, and a model the user names comes first. If the source exceeds the model's reference length, take the measured route with a shell or swap the part that fits and state what was left out.
- **Voice:** When the user wants their own voice too, ask for 10–30 seconds of clean solo speech, attach it as `reference_audio`, and add to the prompt: `<Name> speaks the same lines with the same timing, in the voice from @material:<voice sample>.` Clone only the user's own voice or one they are authorized to use.
- **Identity:** Attach the user's own photos—clearest frontal photo first, code-cropped to head and shoulders when the face is small. Do not redraw the person with an image model first (each redraw moves the face away from the photo).
- **Prompt (short, positive, English—do not re-tell the action shot by shot or describe the face in words):**

```text
Video edit of @material:<source> (with HappyWan: "@material:<source> is the source clip; re-create it exactly"). Keep this clip exactly as it is: the same shots and cuts, camera moves, framing, setting, other people, props, lighting, on-screen text, pacing and timing.
@material:<photo 1> @material:<photo 2> show <name>, who replaces <the person as seen in the source, e.g. the woman in the cream puffer jacket>.
Replace that person completely with <name> from @material:<photo 1> in every appearance, including turns, profile views, occlusion and motion blur. <Name>'s complete look comes from the photos: face, hair, skin, build, clothes, footwear and worn accessories. Keep only the original performance, expressions, pose, blocking and timing. The original person must never appear in any frame.
Everything else stays exactly the same.
```

- **Why photos own the whole look:** Keeping the source person's outfit/hair lets the original face bleed through. List only enough words to identify who is replaced, and keep their source outfit only if the user asks or the photos show no clothes (add `<name> wears <the outfit>` after the complete-look sentence). Held props and setting stay. For two people, write one replacement sentence each and note they must not merge or swap.
- **Sound & long/busy clips:** Apply `SKILL.md`'s released-song rule when warned. If specific shots drift or bleed the original face on fast turns, cut only those shots at source cut points (with a shell), edit them in one `create_tasks` batch, retime to clip length, and rejoin in order. If likeness still misses, ask for clearer multi-angle photos rather than redrawing the photo.
