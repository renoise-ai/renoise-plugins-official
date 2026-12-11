---
name: model-routing
description: >
  Choose the best Renoise image, video, or audio model and write prompts for it.
  Always use before any Renoise generation estimate or task, and when the user
  asks for the best model, model comparison, model routing, which model to use,
  or “用哪个模型 / 模型选择”. Use alongside the active generation workflow;
  this Skill does not execute tasks.
user-invocable: false
metadata:
  author: renoise
  version: 0.14.0
  category: media-generation
  tags: [model-routing, prompting, image, video, audio, portable]
---

# Renoise Model Routing

Select by task, not by habit. Then prompt for the selected model instead of sending every model the same generic brief.

## Hard Boundary

Live model capabilities are authoritative for availability, defaults, input roles, combinations, limits, duration, ratio, resolution, and audio controls. This Skill contains only researched routing preferences and prompting styles.

1. Preserve a model explicitly named by the user, or one you presented as selected in the plan or estimate. If it cannot do the job, explain why and the replacement you propose, and switch only after the user agrees. A named model this guide does not list may still be live: check `list_models`, or run `estimate_cost` with that model, before you tell the user it is unavailable. Never say a model does not exist or cannot be used without that check.
2. Filter candidates by the live capabilities required by the task.
3. Route only to the newest live generation of a model family; older generations remain available only when the user explicitly names one.
4. Choose the best specialist below.
5. Use the live `isDefault` model only when no specialist clearly fits or candidates tie.
6. Inspect the selected model's live guidance before writing the final prompt.
7. Let the selected model's profile override generic prompt-craft advice when prompt structure, density, or reference wording conflicts.
8. Never pass a role or parameter merely because this guide mentions a public model capability; the Renoise deployment may expose a narrower contract.

Live availability alone is not a routing recommendation. Omit older generations, fully dominated models, and models without a clear task advantage; an explicitly named model still follows rule 1.

## References and Edits

- Keep the authoritative identity or product references across iterative edits: send them in every related task alongside the latest composition or edit source, state each reference's job, and never treat a transformed intermediate as the replacement. When a reference limit forces a choice, keep the original anchor.
- For an edit or continuation, keep the source's aspect ratio when the model supports it; analyze the source when the ratio is unknown, and follow the model's live guidance for source-following ratios.
- Before generating with references, check every requirement the live capabilities state (format, duration, size, count) against what analysis or metadata shows. A source that breaks one would be rejected: convert or trim it with code first.

## Real People From a Photo

Whenever a task puts a real person from the user's photo into an image or video (a face or person swap, a template with the user's photo, a portrait edit), the face must read as that person, not a prettier stranger. Every image and video model drifts toward a slimmer, younger, retouched face unless told not to, and a written description of the face pulls it further toward a generic one. A template's own stricter rules still apply.

- Route by what happens to the person. When the person is re-posed, re-dressed, re-lit, swapped into another person's place or placed in a new scene or template, use `nano-banana-3`, at 2k when the person is small in the frame; give it at most 4 references of the person, the head-and-shoulders crop first. Seedream keeps drifting to a slimmer, younger face whatever the prompt says. Use `seedream-5-5` only when the person must stay untouched and only the rest of the photo changes (a new background, an object, a colour).
- Reference the person, never describe them. Name the photo as the identity reference (`the person in @material:<ID>`) and do not write their face shape, eyes, nose, skin, age or ethnicity in words. Describe only what the user asked to change: clothes, hairstyle, pose, scene.
- Add an identity lock to the prompt, in English, close to this: `IDENTITY LOCK: reproduce this exact person with a photographic identity match: the same bone structure, face shape and width, cheeks, eye shape and eyelids, brows, nose, lips, jawline, skin tone and skin texture. Copy the face from the reference; do not reinterpret or idealize it. Do NOT beautify, do NOT slim the face, do NOT make them look younger, do NOT average them with other faces. No beauty filter, no digital smoothing, no airbrushing, no plastic or waxy skin.` A soft line such as "keep the identity" is not enough.
- Never ask for `flawless`, `glowing` or `radiant` skin, `beautiful`, `perfect features` or other beauty words for a real person.
- Keep their body as in the photo too: the same build, height and proportions. Do not slim, enlarge, curve or sexualize it unless the user asked for that change.
- Give the model a large, upright face: put a head-and-shoulders crop of the photo first among the identity references and the full photo after it. If the photo is sideways, upside down, blurry, very small, in profile or has several people, ask for a clearer one before a paid task.
- When the person is small in the frame (full body, wide shot), render the image at 2k rather than 1k so the face keeps enough pixels.
- Do not make an intermediate image of the person (a look frame, a character sheet or a first frame) unless the workflow requires one. When it does, check its face against the photo before using it, and redo it rather than pass a drifted face forward.
- After the result arrives, compare the face with the photo. If it reads as a different person, say so and redo it with a closer crop or one more photo instead of delivering it as a match.

## Routing Questions

Classify the request before selecting:

- **Kind:** image, video, or audio.
- **Operation:** create, edit, continue, interpolate, animate a reference, or upscale.
- **Priority:** final quality, strict instruction following, aesthetics, identity consistency, speed, or cost.
- **Structure:** exact text/layout, one cinematic shot, multi-shot narrative, dialogue performance, music, or a complete audio scene.
- **References:** none, one source image, several identity/style references, source video, endpoint frames, or voice/audio references.

Do not call a model “best” without naming the task it is best for.

# Image Routing

## Decision Order

Use the most specific row that fits; a general row is the fallback when no specialist row does.

| Task | Prefer | Why |
|---|---|---|
| Exact text, UI, diagrams, ads, packaging, compositing, or peak final quality; a real person from the user's photo follows Real People From a Photo | `gpt-image-2.6-sunburst` | The default GPT Image model: route any GPT Image request that names no version here; use `gpt-image-2.6-flare` when explicitly requested. Image references guide transformations, but neither variant exposes mask inpainting. |
| Animated GIF (loops, stickers, reaction images, simple motion) | `gpt-image-2.6-sunburst` with `outputFormat: "gif"` | The only live model that outputs a GIF. Pick a frame size (`gifSize`), a frame count within that size's range (`frameCount`) and a frame duration (`frameDurationMs`) from the live contract; a GIF takes no resolution or ratio and can take up to 16 reference images, but no mask. |
| General photorealistic or commercial image (product, portrait of an invented person, lifestyle), a series of local edits on one image, or a transparent-background asset; a real person from the user's photo follows Real People From a Photo | `seedream-5-5`, the live image default | Realistic lighting, materials and skin, unedited areas held steady across many rounds of local edits, accurate small and dense text, and alpha output, at about half the per-image cost of GPT Image and Nano Banana. Mid-pack on blind text-to-image preference: when peak quality matters more than cost, use `gpt-image-2.6-sunburst`; check hands, anatomy, and small objects such as eyeglasses. |
| Fast, inexpensive drafts and simple variants | `grok-image` | Lowest-cost live image tier for quick iteration; move the chosen direction to a specialist for the final. |
| Extreme aspect ratios (1:4 to 8:1), Google-family work, several references, multilingual localization, or conversational iteration | `nano-banana-3` | The current Google-family model, balancing quality, latency, text, reference reasoning, and broad formats. |
| Aesthetic exploration, stylized art direction, editorial mood, or concept art | `mj-v8.2` | Current Midjourney generation and strong aesthetic prior. |
| New content in the exact visual style of a supplied image (brushwork, palette, texture, rendering), kept the same across many images | `mj-v8.2` with that image as a `style_reference` plus a written style paragraph | Midjourney's style reference copies a look more faithfully than other models; a reference alone drifts toward generic realism, so the written paragraph pins it down. |
| xAI image request | `grok-image` for lower-cost iteration; `grok-image-quality` when higher quality justifies the added cost | Both support direct natural-language generation and editing through the live Renoise contract. |

## Image Prompting Styles

### GPT Image 2.6 — production brief

For complex production briefs, use labeled, ordered instructions:

```text
USE: [ad / packaging / UI / infographic / edit]
SCENE/BACKGROUND: ...
SUBJECT: ...
COMPOSITION: ...
LIGHTING/MATERIALS: ...
EXACT TEXT: "..." with placement, hierarchy, font character, and color
PRESERVE: identity, geometry, layout, logo, and all unmentioned elements
CHANGE ONLY: ...
AVOID: ...
```

- Route a generic GPT Image request to GPT Image 2.6 Sunburst; use Flare when explicitly requested. Neither live contract supports mask inpainting.
- For a GIF, describe the motion across the loop (what moves, from where to where, and how it returns to the first frame); keep the subject and background stable so the frames read as one shot.
- Put literal in-image text in quotes and specify hierarchy and placement.
- For image-to-image transformations, say **change only X; preserve everything else**.
- Identify every reference by its job: source, identity, product, layout, or style.
- Prefer one-change iterations over rewriting the whole brief; do not promise mask inpainting.

### Nano Banana 3 — conversational creative direction

```text
[Subject] + [action] + [location] + [composition] + [style]
Camera/viewpoint: ...
Lighting/materials: ...
Exact text: "..."
Keep unchanged: ...
```

- Start with a clear operation verb and use positive, concrete natural language.
- For references, state each source's job, the relationship among them, and the new scenario.
- For edits, separate the requested change from what remains unchanged; repeat preservation requirements on later turns.
- Quote exact visible copy and specify its hierarchy, placement, visual character, and localization target.
- Relate multiple references explicitly and iterate conversationally.

### Seedream 5.5 / 5.0 Pro — design brief

Put the deliverable format first, then subject, layout, light, exact text, and invariants:

```text
[DELIVERABLE FORMAT and ratio/use case]
Subject and setting: ...
Layout and spatial relationships: ...
Lighting, materials, and palette: ...
Exact visible copy: "..."
Keep exactly: ...
```

- Specify dense layout, multilingual copy, materials, local edit regions, and everything the edit preserves.
- Seedream 5.5 holds unedited areas steady across many rounds of local edits and renders small, dense text more accurately than 5.0 Pro: for a series of edits, change one thing per round on the previous output and name what stays.
- Describe realistic light, materials and skin plainly; avoid beauty-filter words that push toward a glossy, overexposed look.
- For a transparent background (a logo, sticker, cut-out subject or overlay), ask for it in the prompt: Seedream 5.5 then returns a PNG with an alpha channel. End the prompt with `Output requirement: transparent background. Render only the subject on a fully transparent background (PNG with alpha channel), with no background scene, backdrop color or floor.` Without it the background is opaque.
- Assign each reference a clear role and avoid vague pronouns in multi-reference edits.

### Midjourney — aesthetic visual phrase

Use a concise visual description, not a requirements document:

```text
[subject], [medium], [environment], [lighting], [palette], [mood], [composition]
```

- Prefer concrete visual nouns and adjectives over keyword spam.
- Name the lighting and composition that matter instead of relying on “cinematic.”
- Use Midjourney for look development rather than text-heavy layouts or surgical edits.
- To match a supplied image's style, pass it as `style_reference` and open the prompt with a 60–90 word English style paragraph, then one or two sentences of new content. The paragraph covers, in order: rendering (medium, brushwork), shapes and edges, palette (lights, shadows and accents named separately), lighting (direction, warmth, contrast), framing and mood. Describe how it is painted, never what is in the reference, and name no artist, studio or franchise. A reference with only "match this style" drifts toward generic realism. Use `reference_image` only when the image's content or composition should carry over.
- For one look across a series, give every image the same `style_reference` and the same style paragraph word for word; when the user says something is off, change only that part of the paragraph.
- Midjourney copies everything in a `style_reference`, frames included. If the image is a screenshot or has UI chrome, borders, letterboxing, watermarks or text overlays, crop it to the artwork and upload the crop before using it. If results still come out with borders, fix the reference and regenerate; do not crop and re-deliver the generated candidates.
- Midjourney V8.1 / V8.2 default to `2k` (native high resolution); choose `1k` only when the user wants a quick or cheaper draft.
- One Midjourney task returns four candidates. When the user asks for four images, create one task, not four; for more, create one task per four images.
- Write Midjourney prompts in pure English (non-English prompts often produce garbled text watermarks) and omit CLI flags such as `--ar`, `--v`, `--hd`, `--stylize`, `--sref`, or `--no`—pass ratio, resolution, and reference roles through task fields; text and watermarks are excluded by default.
- For isolated concept assets (characters, weapons, props, vehicles), add `solid grey background, concept art design` unless a setting is requested so silhouettes stay clean for reuse; for scenes, architecture, or interiors, never use a plain grey background—describe spatial depth and environmental lighting instead.
- When carrying one world across different subject types (such as armor to a weapon, vehicle, or building), translate the defining physical materials into the new object's structure alongside the shared `style_reference`.

### Grok Imagine Image — concise scene direction

```text
[subject doing action] in [setting], [camera/framing], [lighting], [material/style]
```

- Use standard for lower-cost iteration and Quality when the higher-quality tier is worth the added cost.
- For edits, attach the source image or images and describe the requested change directly.
- Keep the prompt concrete enough that the main subject and action remain dominant.

# Video Routing

## Decision Order

Use the most specific row that fits; a general row is the fallback when no specialist row does.

### Primary Routing

| Task | Prefer | Why |
|---|---|---|
| Putting the user's person into a reference video in place of someone in it: a face-swap or person-swap template, or `video-remake`'s person swap | `seedance-2.5-flash` at 720p | The likeness needs pixels: at 480p a full-body face is a few dozen pixels, soft and drifting through turns, while 720p keeps the photo's features. Flash takes the same edit, reference-video and image roles for about a quarter more than the full model at 480p and well under it at 720p. This sets the resolution too, over a template's own 480p. Use `seedance-2.5-byteplus` when the user asks for 1080p or the task needs more references than Flash takes, and keep Seedance 2.5 Unlimited when the user's allowance covers the task. |
| Source-video edits, forward/backward extension, 4K delivery, lip-sync dialogue, product templates, quiet ambient scenes, heavy mixed references, or general fallback | `seedance-2.5-byteplus` (`seedance-2.5-flash` for faster, cheaper 480p–720p) | Highest reference limits and highest usable-shot rate; handles edits, extensions, lip-sync, product consistency, and quiet ambience cleanly. Use `seedance-2.5-flash` when 1080p/4K and large reference counts are not needed—including budget/fast 480p–720p shots that need first/last frames or silent output (`audioGeneration: false`), which MAGI-2 cannot do. |
| Budget 1080p video, text-to-video, beat-synced multi-shot cuts, or rhythm-driven remix templates (no first/last frames, lip-sync, strict cross-cut person/product continuity, silent output, or source-video edit) | `magi-2` | 1080p at about a sixth of Seedance 2.5's per-second price (~3 min median) and hits every beat of long text or multi-shot prompts reliably. 4–30 seconds, native audio always on (do not pass `audioGeneration`), up to 10 reference images, 5 reference videos and 5 reference audio clips (reference audio needs an image or video beside it); no first/last frames. Route person swaps, edits, product templates, lip-sync, silent clips, or endpoint-frame work to Seedance 2.5 / Flash or HappyWan instead. |
| Single shots of 31–45 seconds, fine hand/object physics (melting, opening, pouring), big expressive acting, reference-video style transfer, or quality-first reference-image person/product shots and first/last frames | `happywan` | Strong on reference-driven faces, hands, object physics, big expressions, style transfer, endpoint frames, and 2–45s single takes (up to 70 materials). Always tell the user it takes about 10 minutes before starting. Do not use for quiet scenes (tends to add background music), long text-only shots (can drift), lip-sync, or video editing/extension, and never pick HappyWan Prime unless the user names it; for speed-sensitive 480p/720p reference or endpoint-frame work, use `seedance-2.5-flash` instead. |
| Digital human: a person talking or singing to camera (talking head, presenter monologue, dubbed avatar, lip-synced song), in the model's own voice or to a given voice track | `wan3.0-video`, through the `ai-avatar` skill | Takes of up to 30 seconds joined in order, so any length works; for a given voice, each take carries one piece of the track (at most 15 seconds) as reference audio, is lip-synced to it and plays it as its soundtrack, while hands, products and camera still follow the prompt. Outside digital humans, use `wan3.0-video` (or Wan 3.0 Prime) only when the user asks for Wan by name—never as a general budget default. `omnihuman-2.0` only when the user names it. |
| Translate a video's speech into another language: the same picture, music, and effects, with each speaker re-voiced in the target language in a voice like their own | `eleven-dubbing-v1` | Dubs one source video of 1–300 seconds into a same-length mp4, billed per second of the source; it does not re-time lips, so for an on-camera presenter whose mouth must match, generate the translated lines with text-to-speech and lip-sync them take by take with `wan3.0-video` as in the digital-human row. |
| Upscale an existing video without changing its content | `upscale-video-topaz-starlight-2.6` | Dedicated restoration/upscaling model (Starlight Precise 2.6, which replaces 2.5): 1080p or 4K from a 1–150 second source, with optional sharpness and frame interpolation to 30 or 60 fps; use a generation or editing model when objects, motion, timing, or style should change. |

### Other Specialists & Named Families

Use these only when their specific capability is needed or the user names the family—do not route general work here over the primary models above.

| Task | Prefer | Why |
|---|---|---|
| Short 720p generation, text rendering, or 3s source-video edit within its narrow live contract | `gemini-omni-flash` | Strong short-form instruction following, multi-shot generation, and conversational editing. |
| H3-family 2K delivery, high-fidelity endpoint control, or focused multimodal references | `hailuo-h3` | Full-quality tier with image/video/audio references; choose it when Max's live contract cannot meet the task. |
| Fast H3-family text-to-video, first/last-frame, or reference-to-video with image/video/audio sources | `hailuo-h3-max` | Faster multimodal tier when its live quality and resolution fit; suitable for source-video variants without discarding the source. |
| Fastest, lowest-cost H3-family text-to-video or first/last-frame generation without generic references | `h3-max-turbo` | Turbo supports text and endpoint frames, not reference image/video/audio inputs; use H3 Max or H3 for references. |
| A single shot delivered at 2K or 4K from text or first(/last) frames, with native sound and no other references | `flux-3-video` | The cheapest 2K/4K single shot (upscaled from the same generation), 5–20 seconds, and cheaper per second than Seedance 2.5 at 1080p; it takes no reference images, video, or audio. |
| Kling-family work, 3–30 second shots at up to 4K with up to 10 reference images and 5 reference videos | `kling-4.0-omni` for any reference; `kling-4.0` for text-to-video or first(/last) frames only | The current Kling generation, at about Seedance 2.5's per-second price; native audio is always on, and frames and references do not mix. |
| Image-driven video at 2K/4K, or 1–15 reference images with optional reference audio | `vidu-q4` | Needs a first frame or reference images (no text-to-video), up to 16 seconds; slow, especially at 2K/4K. |
| xAI one-image animation with native sound | `grok-video-1.5` | Newest Grok video generation; the current Renoise contract requires exactly one input image. |

### Tier and version notes

- Within the H3 family, use full H3 when its higher-quality output or 2K matters; choose H3 Max when speed/cost matters and its live image/video/audio reference roles, combinations, and output quality fit. Turbo is the text/first/last-frame budget tier, not a generic reference mode. A source video needs `reference_video`; `first_frame` alone is not equivalent.
- Within FLUX 3, use FLUX 3 Video for 2K/4K or 9:21; choose `flux-3-max` when the shot stays at 720p/1080p and the user asks for FLUX's higher-quality tier, at a higher per-second cost. Independent rankings of FLUX 3 disagree, so do not prefer it over Seedance 2.5 on quality alone.
- Grok's public upstream capabilities may move faster than Renoise's contract. Route from live roles and limits rather than assuming an upstream feature is connected.
- Model preference leaderboards are task-, resolution-, and audio-filter-specific; use them as volatile evidence, not a single aggregate ranking.

## Video Prompting Styles

### Seedance 2.5 — multimodal director brief

Assign each reference an explicit job, then write shots:

```text
References:
- @material:<ID>: subject identity
- @material:<ID>: location/style
- @material:<ID>: motion/camera/voice

Shot 1: framing, subject action, camera move, environment, sound/dialogue.
Shot 2: ...
Continuity: traits and objects that must remain unchanged.
Constraints: no subtitles/logo/watermark unless requested.
```

- Use a few stable identity features rather than an exhaustive biography.
- Give each beat a clear camera behavior; avoid simultaneous conflicting moves.
- Describe body part, speed, force, and physical consequence for actions.
- Externalize emotion through visible behavior and direct dialogue/audio explicitly.
- Begin with the intended result, map every reference to its purpose, then use non-overlapping timestamp ranges or numbered shots with continuity notes.
- For a source-video edit, name the source, the intended change, its time range when relevant, and what remains unchanged.
- For extension, state forward or backward direction and describe the visual, motion, and audio continuity across the source boundary.

### HappyWan — concrete blocking with clean references

Tell the user before starting that it takes about 10 minutes. Never pick HappyWan Prime unless the user names it.

- Keep references clean and consistent: no watermarks or text overlays, same outfit and props across images, and drop conflicting references rather than adding more. When action spans several places, include references that establish each place and how they connect.
- Write `@material:<ID>` mentions (rewritten into numbered image/video/audio labels). Choose frame mode (first frame, first + last, or last alone; omit ratio) or reference mode (up to 50 images, 10 videos, 10 audio clips), never both.
- Write blocking and physical actions as concrete time-coded beats, state where every handled prop ends up (unassigned props tend to vanish), and keep complex multi-item handoffs simple.
- Avoid quiet scenes (tends to add background music), long text-only shots (can drift), lip-sync, and video editing/extension (use Seedance 2.5 for those).

### Wan 3.0 — digital human or by name only

Use only for digital-human lip-sync (`ai-avatar`) or when the user asks for Wan by name; do not choose Wan 3.0 or Wan 3.0 Prime unprompted.

```text
[subject and action], [setting], [one camera move], [lighting/style].
References: @material:<ID> identity / @material:<ID> motion / @material:<ID> sound.
Audio: dialogue, effects, or ambience — or no audio.
```

- Keep each job to one brief shot or a short causal sequence; route multi-beat narratives, edits, and extensions to Seedance 2.5.
- Write `@material:<ID>` mentions; the live contract rewrites them into Wan's numbered image/video/audio labels.
- Choose frame mode (first frame, optionally with a last frame) or reference mode, never both; a last frame alone is rejected.
- Never ask Wan to edit, extend, continue, remove, or replace content in an existing video.
- To lip-sync to a given voice, pass one piece of at most 15 seconds as reference audio and say the person lip-syncs to it word for word; the piece plays as the take's soundtrack. Cut a longer track at pauses into pieces, one take each.

### Gemini Omni Flash — conversational generation/editing

- For creation: write a direct natural-language brief with subject, action, camera, setting, visible text, and desired audio.
- Gemini readily creates multi-shot clips; say “single continuous shot,” “single unbroken scene,” or “no scene cuts” when continuity is required.
- Use natural time phrases or `[0–3s]` blocks for important beats.
- For editing: identify the source, say **change only X**, and list what remains unchanged.
- Make one edit per turn when possible; use follow-up refinement rather than replacing the entire prompt.

### MiniMax H3 family — mode-specific audiovisual plan

Choose one mode that the selected model exposes. Full H3 and H3 Max can use generic reference mode when their live roles allow the specific image/video/audio mix; H3 Max Turbo supports text and first/last-frame modes, not generic references. Frame and reference roles are separate modes — do not combine them unless the selected model's live guidance explicitly permits it:

- **Text-to-video:** state the subject, action over time, camera movement, setting, lighting, and sound intent directly.

- **First frame:** describe only the motion, camera path, action development, and sound after the supplied opening state.
- **Last frame:** describe the plausible path that converges on the supplied ending.
- **First + last:** describe the continuous transition between states; avoid re-describing the two stills. Prefer one coherent shot unless a cut is essential.
- **Reference mode (H3 / H3 Max when live):** assign each image, video, and audio an explicit identity, motion, style, voice, action, or sound job. Attach the authorized source video directly when its motion/timing matters, and check the selected model's live duration and role-combination limits.

For complex reference work use:

```text
References: each @material:<ID> image/video/audio and its job.
Task summary: target result and what each source contributes.
Preserve: identity, motion, voice, style, or content that carries over.
[Shot 1] Visual action, camera motion, dialogue, and diegetic sound.
[Shot 2 at time] Cut and continuation.
Overall soundscape: ambience, Foley, and non-verbal sound.
Non-diegetic music: instrumentation, tempo, dynamics — or none.
```

Specify camera **type + amplitude + speed** only when they matter. Keep dialogue exact, label speakers consistently, and separate in-scene sound from background score.

### MAGI-2 — beat-synced timeline, describe each reference in words

```text
[subject and action], [setting], [camera], [lighting/style].
References: the woman in @material:<ID>, the dance in @material:<ID>, the beat of @material:<ID>.
Sound: dialogue, effects, ambience, or music it should make.
```

- Strong on explicit shot-by-shot or beat-synced text scripts; avoid it for lip-sync, strict cross-cut person/product consistency, silent clips, or source-video edits.
- The system strips the `@` from each material mention and keeps only the name, so say in words what each material is and what it is for; never write `Image1` or `Video1` yourself.
- Leave `audioGeneration` out: sound is always generated, so describe the sound you want in the prompt.
- No first or last frame: to start from a still, pass it as a reference image and say it is the opening shot (or use Seedance 2.5 / Flash or HappyWan when exact endpoint frames matter).
- Reference videos and audio clips are 2–30 seconds each and at most 30 seconds together; trim longer sources with code first.
- The prompt may be empty when references carry the brief, and can be up to 15,000 characters.

### Grok Imagine Video — animate the change

For image-to-video, do not re-describe the static source:

```text
[subject motion/change], [one camera move], [atmosphere/lighting change].
Sound: specific dialogue/SFX/ambience; no music if unwanted.
```

- Use one primary action or a short causal sequence and front-load the important motion.
- Attach exactly one input image and describe the change from that starting frame.
- Give the attached image a clear visual or motion job.
- Request dialogue, effects, ambience, or music explicitly when native audio matters.

### OmniHuman 2.0 — the audio drives the performance

Only when the user asks for OmniHuman by name; digital humans otherwise go to Wan 3.0.

The voice track is the script: write and generate the audio first (usually `gemini-3.8-flash-tts` from the exact lines, `seed-audio-1.5` when the voice must be cloned from an authorized recording or the delivery acted, or the user's authorized recording itself), check it is speech or vocals of 4–300 seconds, then pass it with one portrait.

- Use a single, front-facing or three-quarter portrait with the face and mouth unobstructed; the framing of the image is the framing of the video.
- The prompt is optional; when used, describe expression, gestures, and subtle camera behavior, never new dialogue.
- Do not pass duration, ratio, or resolution: length follows the audio and output is 720p.
- Pure instrumental audio is rejected; for a song, pass the vocal track.

### Topaz Starlight — no creative prompt

Upscaling is not regeneration. Supply only the source video and settings required by the live capability; do not add a creative prompt or unrelated media inputs. If the user wants content changed, route to a video editing model instead.

- Pass the source as the one `reference_video` and leave `duration` out: the length and frame rate are read from the video, and the price is per source frame.
- `sharpness` 1–5 (default 5; lower is softer): leave it out unless the user asks for a softer or crisper look.
- `outputFps` 30 or 60 interpolates up to that rate when the source is slower; leave it out to keep the source rate. A rate below the source is rejected, and one within about 2 fps of it counts as the same rate (no interpolation).
- `upscale-video-topaz-starlight-2.5` stays callable by name for API clients only; do not choose it.

### ElevenLabs Dubbing — only the target language

Pass the source video as its one `reference_video` and only the target language code as the prompt, one of the live `targetLanguages` (for example `es`, `ja`, `zh`); the source language and the speakers are detected. Leave duration, ratio, and resolution out: the length and the price follow the source. Dub one language per task, so several languages are several tasks. Clear speech dubs best; heavy music or overlapping voices dub worse. Dub only video the user owns or is authorized to localize.

# Audio Routing

| Task | Prefer | Why |
|---|---|---|
| Any music: a song with vocals (from a theme alone, or sung from exact lyrics, optionally with a female or male lead), an instrumental, a score cue, a jingle, or a music bed | `suno-v6` | Ranked first on blind vocal and instrumental music preference (Artificial Analysis, October 2026); two different takes per task to choose from. Custom mode takes exact lyrics and an approximate length (10–360 seconds); `song.instrumental` drops the vocals. |
| Music guided by an image (the mood or look of a picture or frame), or when the user names Lyria | `lyria-pro` | Composes a complete structured piece up to about 3 minutes and can take a guide image; otherwise level with the other models behind Suno V6 on instrumentals. |
| A sung-lyrics song when Suno's two takes both miss and another voice is wanted | `mureka-song-9` | Dedicated sung-lyrics model: lyrics go in their own field with section tags and the style stays in the prompt; one complete song of about 2.5–3 minutes. |
| Re-sing and re-arrange a track the user supplies in a new style, keeping its melody | `suno-v6-cover` | Takes the track as its one reference audio; two takes per task. |
| Continue a track the user supplies from a given second | `suno-v6-extend` | Delivers the whole song (the source up to that second, then the new part); two takes per task. |
| Add a backing arrangement to a vocal or instrument recording the user supplies (an a cappella take, a solo guitar) | `suno-v6-accompaniment` | Keeps the recording and builds the band around it; two takes per task. |
| Rewrite one part of a track the user supplies (new words or a new melody between two timestamps) | `suno-v6-replace-section` | Regenerates only `song.startSec`–`song.endSec`; returns just the new section (around the range, usually somewhat longer), not the whole song, two takes per task. Say so before submitting. |
| Voice-over, narration, a read script, or a two-person dialogue — speech only, from exact lines | `gemini-3.8-flash-tts` | Reads the text exactly in one of 30 preset voices, or as two speakers with a voice each; length and price follow the text. |
| Acted delivery (whispering, laughing, crying, shouting), or exact lines spoken in a voice cloned from 1–6 authorized clips — speech only | `seed-audio-1.5` | A speech-only scene: give each speaker's voice, emotion, and pace with the exact lines, and leave effects and music out. Billed per started minute, so put several short lines in one task; use Gemini TTS when a preset voice read plainly is enough. |
| A complete sound scene with spoken lines (dialogue with effects, ambience, or music), voices cloned from up to 6 clips, more than two speakers, or a long multi-scene piece such as an audio drama or podcast | `seed-audio-1.5` | Up to 6 minutes per generation, up to 6 voice references, strong multilingual speech, and timing control over music, effects, and ambience as well as dialogue; live default audio model. Every spoken line must be written out word for word; a mood-only or music-only prompt is rejected. Billed per started minute, so a clip of a few seconds costs a full minute. |
| Sound for a video that has none: dialogue, effects, ambience, and music timed to what happens on screen | `seed-audio-1.5` with the video as `reference_video` | Generates the soundtrack against the picture (reference audio can clone the voices); returns an audio track to lay under the video in the edit. Priced higher per minute than plain generation. |
| Only the translated speech track of a video (to mix in the edit), a target language ElevenLabs Dubbing lacks (for example `vi`, `th`, `es-MX`, `pt-PT`), or names and terms that must translate a fixed way | `seed-audio-1.5` with `speech.mode: "dubbing"` | Translates and re-voices the dialogue keeping each speaker's voice, emotion, breaths, and laughter, fitted to the original speaking intervals; `speech.glossaries` pins terms. Returns audio, not a video: use `eleven-dubbing-v1` for a finished dubbed mp4. |
| Sound effects or ambience with no spoken lines: foley, impact, whoosh, UI sound, ambience loop, stinger, or a longer bed | `eleven-sfx-v2` | Exact length from 1 to 30 seconds and billed per second; build a longer or layered bed from several effects in the edit. Seed Audio rejects prompts without spoken lines, so use it only when the effects belong to a scene with speech. |

Suno V6 makes music of every kind, vocal or instrumental, and covers, extends, or accompanies a track the user supplies; Lyria composes from a guide image; Mureka sings given lyrics when another voice is wanted; Gemini TTS reads exact lines as clean speech; Seed Audio 1.5 handles acted or cloned-voice speech, complete sound scenes with spoken lines, more than two speakers, long pieces, soundtracks for a silent video, and translated speech tracks; ElevenLabs SFX makes single effects to length.

## Lyria 3 Pro — composer brief

```text
Genre/style: ...
Mood: ...
Instrumentation: ...
Tempo/rhythm: ... BPM
Vocals: instrumental OR voice type, delivery, and language
Lyrics/theme: exact lyrics or subject
Target length: ~N seconds (approximate)
Structure: [Intro] → [Verse] → [Chorus] → [Bridge] → [Outro]
Production: mix character, era, space, dynamics
```

- Explicitly say **instrumental** when vocals are unwanted.
- Name instruments, tempo, vocal range/texture, backing vocals, and language.
- There is no duration parameter: state the target length in the prompt and treat it as approximate; match lyric volume to that length.
- Label sections with `[Intro]`, `[Verse]`, `[Chorus]`, `[Bridge]`, and `[Outro]`; put exact lyrics under the section they belong to.
- Use timestamps only for meaningful structural changes; musical alignment follows bars rather than sample-accurate timing.
- Describe genre, era, instrumentation, and production traits instead of requesting a named artist imitation.
- Use an optional guide image only when the live material roles expose it.

## Suno V6 — pick the mode, get two takes

```text
song: {mode: inspiration}
prompt: an upbeat summer indie-pop song about a road trip with friends, bright female vocals

song: {mode: custom, title: Paper Planes, durationSec: 150}
lyrics:
[Verse]
...
[Chorus]
...
prompt: genre, mood, tempo, instruments, vocal character
```

- Set `song.mode` every time (Extend has none). `inspiration`: the prompt describes the song and the model writes the words; lyrics, title, and length are refused. `custom`: the full lyrics go in `lyrics` with section tags and the prompt holds only the style; the words are required unless `song.instrumental` is true.
- Each task returns two different songs (output 0 and output 1) for the price of one: show both and let the user pick instead of running a second task for choice.
- Length is approximate and settable only in custom mode and Extend (`song.durationSec`); inspiration songs run about 2–4 minutes.
- For an instrumental, cue, or bed under a video, use custom mode with `song.instrumental: true`, the style in the prompt, and `song.durationSec` near the edit's length; fit it exactly in the edit.
- Cover, Extend, Accompaniment, and Replace Section take exactly one source track as reference audio, shorter than 8 minutes, that the user owns or is authorized to use, never a released commercial song. Extend needs `song.continueAtSec` before the end of the source; its prompt is the style of the continuation (usually the source's) and its lyrics are the new words only.
- Replace Section needs `song.startSec` and `song.endSec` within the source (convert "0:30–0:45" to 30 and 45); its prompt is the style of the new part (usually the source's), its lyrics are only the words sung there, and it takes no `song.mode` and no `gender`. The output is the new section alone, so tell the user they get a clip to swap in, not a finished song.
- Set `gender` only when the user asks for a male or female lead, and keep `song.version` at `v6` unless they name another.
- Describe genre, era, instruments, and vocal character, never "in the style of" a named artist.

## Mureka Song 9 — lyrics plus a style line

```text
lyrics:
[Verse]
...
[Chorus]
...
prompt: genre, mood, tempo, instruments, vocal character
```

- Put the full lyrics in the lyrics field with section tags; never put lyrics in the prompt.
- Size the lyrics to a 2.5–3 minute song; the length is not adjustable.
- Choose the lead's gender only when it matters; otherwise let the model pick.

## Gemini 3.8 Flash TTS — the exact lines, read

```text
prompt: Welcome back. Today we...
voice: Sulafat

prompt: Joe: We made it!
        Jane: Barely.
speakers: [{name: Joe, voice: Puck}, {name: Jane, voice: Kore}]
```

- The prompt is only the words to be spoken. Write no delivery direction, stage note, or parenthetical in it, in any language: the model reads them aloud with the lines ("Say warmly: Hello" is spoken as "Say warmly, hello").
- Set the tone with the voice, not the prompt: each voice in the live guidance has a style (warm, upbeat, firm, soft...). Shape pace and pauses with punctuation and line breaks.
- One speaker: pick a `voice` that fits the character from the live guidance (gender and style per voice). Two speakers: omit `voice`, give `speakers` exactly two different names, and write one line per turn as `Name: line` with those names.
- It speaks only: no music, effects, or ambience. Layer those in the edit, or use Seed Audio for a mixed scene.
- Write the lines in the spoken language; keep one task under the live prompt limit and split long scripts into several tasks.

## Seed Audio 1.5 — sound-scene script

```text
Setting/acoustics: ...
Continuous sound bed: ...
Speaker A (age, accent, timbre, emotion, pace): "Exact line."
Action-tied SFX: ...
Speaker B (...): "Exact line."
Music cue and ending: ...
```

- For full-scene work, direct it as a scene; for speech-only work, specify voice identity, performance, pacing, and acoustics.
- Label speakers and exact lines; match prompt language to dialogue language.
- Use clean authorized voice references, or an authorized character image for inferred voice, according to the mutually exclusive live reference modes.
- Clone only the user's own voice or a voice they are authorized to use, never a public figure or another person without consent. Each clip should be one person speaking clearly, with no music or other voices.
- Acted speech: put the delivery in the speaker's description (`Speaker A (young woman, whispering, frightened, slow)`), never inside the quoted line, and write no effects or music when only the voice is wanted.
- ElevenLabs TTS is no longer routed: acted single-speaker lines and cloned voices come here.
- Use concrete Foley and ambience; onomatopoeia can clarify transient sounds.
- Write every spoken line word for word after its speaker (`A woman says: "Let's go."`); a prompt with no spoken lines is rejected, so send effects and ambience without speech to `eleven-sfx-v2` and music to a music model.
- Timestamps work for music, effects, and ambience as well as dialogue (`0:00–0:08 rain on a tin roof; 0:05 door slams; 0:20 piano enters, fades out by 0:45`). Keep them coarse: ByteDance notes that adherence to complex timestamp instructions and to parts of long, dense prompts can slip, so split a very dense multi-minute script into several tasks.
- With a `reference_video`, the picture sets the timing: say which on-screen events get which lines, effects, and music, and leave exact timestamps out unless a moment must land precisely.
- Dubbing ignores the prompt: set `speech.targetLanguage`, and add `speech.glossaries` for names, brands, and terms.

## ElevenLabs Sound Effects — one sound, described physically

Describe the source, action, material and texture, and the space (for example "heavy oak door slams shut in a stone hallway, short echo"). Set the duration to the effect's real length, and ask for one effect per task; layer several effects in the edit.
