# Prompt Craft

Cross-model film craft for generation prompts. The selected model's brief in `../../model-routing/SKILL.md` decides structure, length, timestamps, reference wording, and reference quality gates; where they differ, `model-routing` wins.

## Say What the Camera Sees

- Write like a director dictating on set, not a screenwriter summarizing: subject, visible action with a physical result, and objects with material, size, and color. Replace abstract words ("premium", "cinematic", "emotional") with light, material, motion, and reaction.
- Front-load the essentials (subject, action, scene) and add detail only to control what matters or what failed. First sentences carry the most weight.
- One main action per shot (two at most); no shot under ~1.5s when a person or product moves.
- One named camera move per shot with its duration ("dolly push-in over 3 seconds") and one focal length; avoid vague motion adjectives ("dramatic zoom").
- Soft words ("slowly", "glides") pull toward slow motion; when speed matters, say "real-time motion".
- From a first frame or still: describe only what moves and what the camera does; restating the static picture works against it.

## Shots and References

- Several models cut on their own: for one take, open with "single continuous shot, no cuts". For multiple shots, number them with seconds summing to the clip and name each cut or transition.
- Inspect and clean user images before attaching them per `../../model-routing/SKILL.md` (References and Edits).
- Give each reference one job and say what **not** to copy: "the woman's face from @material:101 only; do not copy its framing, background or light". Prefer tight face crops and clean product shots; state proportions in words.
- Place each `@material:{id}` beside what it controls, separated by a space or punctuation, and repeat it whenever that subject appears.
- To modify an existing video rather than make a new one, say edit, name the one change, and add "keep everything else unchanged".

## Characters, Sound, Exclusions, and Adaptation

- **Characters:** Reference + 2–3 identifying details (hair shade/length, skin tone, garments as texture + cut + color) + one behavioral trait ("she always has an explanation" shapes posture and expression). Repeat identifying details in every shot—never just a name—and keep screen direction consistent.
- **Sound:** Write native audio per beat and by material ("a hollow metal ring as the thermos lands"), layering ambience, action, and voices. When the piece will be edited, ask for "no background music" and add music in the edit. For dialogue, quote exact lines with speaker ("she says to camera: '…'") in the spoken language, 1–2 short lines per 5–8s, face in medium close-up or closer, and "no subtitles". Exact or long speech gets its voice generated first (see `model-routing` digital human).
- **Exclusions:** State what should be there ("locked-off tripod, the camera does not move", "exactly one bicycle") instead of negative lists. Keep only targeted exclusions for common slips: no subtitles, no background music, or a style the model drifts into ("not anime", "not photorealistic").
- **Adapting a source:** Keep visual, emotionally intense, self-contained scenes; cut exposition and transitions; externalize inner thought as action and expression; merge redundant scenes.
