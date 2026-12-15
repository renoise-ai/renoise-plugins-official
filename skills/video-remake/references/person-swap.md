# Person Swap (edit route of `video-remake`)

Replace one (or two) people in the source video with the user's person while keeping scene, camera, action, other people, and on-screen text unchanged. Skips slot images and `{{slot_id}}` templates—goes straight into a video edit. Also read `../../model-routing/references/real-people.md`.

- **Model & form:** Pick a video model whose live guidance edits a source video (`seedance-2.5-flash` at 720p by default via `model-routing`) and submit in its **edit form** so output matches source length, framing, and timing. If the source exceeds the edit length range, take the measured route with a shell or edit the part that fits and state what was left out. If instructions rule out every edit-form model, fall back to `SKILL.md`'s single-generation route.
- **Identity:** Attach the user's own photos—clearest frontal photo first, code-cropped to head and shoulders when the face is small. Do not redraw the person with an image model first (each redraw moves the face away from the photo).
- **Prompt (short, positive, English—do not re-tell the action shot by shot or describe the face in words):**

```text
Video edit of @material:<source>. Keep this clip exactly as it is: the same shots and cuts, camera moves, framing, setting, other people, props, lighting, on-screen text, pacing and timing.
@material:<photo 1> @material:<photo 2> show <name>, who replaces <the person as seen in the source, e.g. the woman in the cream puffer jacket>.
Replace that person completely with <name> from @material:<photo 1> in every appearance, including turns, profile views, occlusion and motion blur. <Name>'s complete look comes from the photos: face, hair, skin, build, clothes, footwear and worn accessories. Keep only the original performance, expressions, pose, blocking and timing. The original person must never appear in any frame.
Everything else stays exactly the same.
```

- **Why photos own the whole look:** Keeping the source person's outfit/hair lets the original face bleed through. List only enough words to identify who is replaced, and keep their source outfit only if the user asks or the photos show no clothes (add `<name> wears <the outfit>` after the complete-look sentence). Held props and setting stay. For two people, write one replacement sentence each and note they must not merge or swap.
- **Sound & long/busy clips:** Apply `SKILL.md`'s released-song rule when warned. If specific shots drift or bleed the original face on fast turns, cut only those shots at source cut points (with a shell), edit them in one `create_tasks` batch, retime to clip length, and rejoin in order. If likeness still misses, ask for clearer multi-angle photos rather than redrawing the photo.
