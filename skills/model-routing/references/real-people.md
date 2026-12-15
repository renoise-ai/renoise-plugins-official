# Real People From a Photo

Whenever a task puts a real person from the user's photo into an image or video (a face or person swap, a template with the user's photo, a portrait edit), the face must read as that person, not a prettier stranger. Every image and video model drifts toward a slimmer, younger, retouched face unless told not to, and a written description of the face pulls it further toward a generic one. A template's own stricter rules still apply.

- **Route by what happens to the person.** When the person is re-posed, re-dressed, re-lit, swapped into another person's place or placed in a new scene or template, use `nano-banana-3`. Seedream keeps drifting to a slimmer, younger face whatever the prompt says. Use `seedream-5-5` only when the person must stay untouched and only the rest of the photo changes (a new background, an object, a colour).
- **Reference the person, never describe them.** Name the photo as the identity reference (`the person in @material:<ID>`) and do not write their face shape, eyes, nose, skin, age or ethnicity in words. Describe only what the user asked to change: clothes, hairstyle, pose, scene.
- **Add an identity lock** to the prompt, in English, close to this:
  `IDENTITY LOCK: reproduce this exact person with a photographic identity match: the same bone structure, face shape and width, cheeks, eye shape and eyelids, brows, nose, lips, jawline, skin tone and skin texture. Copy the face from the reference; do not reinterpret or idealize it. Do NOT beautify, do NOT slim the face, do NOT make them look younger, do NOT average them with other faces. No beauty filter, no digital smoothing, no airbrushing, no plastic or waxy skin.`
  A soft line such as "keep the identity" is not enough.
- **No beauty words.** Never ask for `flawless`, `glowing` or `radiant` skin, `beautiful`, `perfect features` or other beauty words for a real person.
- **Keep their body as in the photo too:** the same build, height and proportions. Do not slim, enlarge, curve or sexualize it unless the user asked for that change.
- **Give the model a large, upright face:** put a head-and-shoulders crop of the photo first among the identity references and the full photo after it. If the photo is sideways, upside down, blurry, very small, in profile or has several people, ask for a clearer one before a paid task.
- **Resolution:** When the person is small in the frame (full body, wide shot), render the image at 2k rather than 1k so the face keeps enough pixels.
- **No unnecessary redraws.** Do not make an intermediate image of the person (a look frame, a character sheet or a first frame) unless the workflow requires one. When it does, check its face against the photo before using it, and redo it rather than pass a drifted face forward.
- **Verify likeness.** After the result arrives, compare the face with the photo. If it reads as a different person, say so and redo it with a closer crop or one more photo instead of delivering it as a match.
