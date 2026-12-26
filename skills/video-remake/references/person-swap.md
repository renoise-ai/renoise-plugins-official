# Person swap in a supplied video

Start from the source clip and original photos. Read `model-routing/references/real-people.md`. Identify who changes and whether the user wants just the face, a new whole appearance or a new performance. Keep other people distinct. Skip generated slot images.

1. **Choose the mode** using `model-routing/references/video.md`. A source edit prioritizes timing and blocking. A fresh take prioritizes likeness and can change the staging. Explain the tradeoff before changing an agreed edit.
2. **Attach original photos** as `reference_image`. Use a clear angle, optionally a second view for turns. Crop a copy with code if needed. Keep requested clothing and props explicit. For two people assign a separate reference and a visible identifier to each.
3. **Give the model a short instruction.** Example for a face change with the original clothes retained.

   > Edit @material:101. Replace the presenter in the cream jacket with the person in @material:102 throughout, including the turn toward the window. Keep the cream jacket, gestures, cup, second speaker, camera and timing.

   For a full appearance change, state which clothing and hairstyle come from the photos. For a fresh take, describe the new scene and name the motion to borrow.
4. **Sound.** A voice sample for new words requires authorization. For a specific recording, reference it for timing if supported, then align the original track and mute duplicate speech. Follow the parent skill's soundtrack rules.
5. **Verify.** Compare the result with both originals through turns, occlusions and cuts. Check speech, text and props. If an exact overlay must survive, composite it from the source. For long clips split on clean cuts and report any excluded section. Isolate defects and follow the approved repair scope before another paid attempt.
