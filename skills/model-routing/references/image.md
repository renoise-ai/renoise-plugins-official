# Image Routing

Use the most specific row that fits; a general row is the fallback when no specialist row does. When putting a real person from the user's photo into an image, also read `references/real-people.md`.

## Decision Order

| Task | Prefer | Why |
|---|---|---|
| Exact text, UI, diagrams, ads, packaging, compositing, or peak final quality | `gpt-image-2.6-sunburst` | Default GPT Image model: route any generic GPT Image request to GPT Image 2.6 Sunburst; use Flare (`gpt-image-2.6-flare`) when explicitly requested. Image references guide transforms; neither variant exposes mask inpainting. |
| Animated GIF (loops, stickers, reaction images, simple motion) | `gpt-image-2.6-sunburst` with `outputFormat: "gif"` | Only live GIF model. Pick `gifSize`, `frameCount`, and `frameDurationMs` from the live contract; takes no resolution/ratio, up to 16 reference images, no mask. |
| General photorealistic/commercial image (product, invented portrait, lifestyle), multi-round local edits, or transparent-background asset | `seedream-5-5` (live image default) | Realistic light, materials and skin, steady unedited regions across local edits, accurate small/dense text, and alpha output at ~half the cost of GPT Image / Nano Banana. For peak blind T2I quality over cost, use `gpt-image-2.6-sunburst`; check hands, anatomy, eyeglasses. |
| Fast, inexpensive drafts and simple variants | `grok-image` | Lowest-cost live image tier for quick iteration; move the chosen direction to a specialist for the final. |
| Extreme ratios (1:4 to 8:1), Google-family work, multi-reference reasoning, multilingual localization, or conversational iteration | `nano-banana-3` | Current Google-family model balancing quality, latency, text, reference reasoning, and broad formats. |
| Aesthetic exploration, stylized art direction, editorial mood, or concept art | `mj-v8.2` | Current Midjourney generation with strong aesthetic prior. |
| New content in the exact visual style of a supplied image, kept consistent across a series | `mj-v8.2` with `style_reference` + written style paragraph | Midjourney's `style_reference` holds a look more faithfully than other models; the written paragraph prevents drift toward generic realism. |
| xAI image request | `grok-image` (drafts); `grok-image-quality` (final) | Direct natural-language generation and editing through the live contract. |

## Image Prompting Styles

### GPT Image 2.6 — production brief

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

- Route a generic GPT Image request to GPT Image 2.6 Sunburst; use Flare when explicitly requested. Neither exposes mask inpainting.
- For a GIF, describe the motion across the loop (what moves, from where to where, how it returns to frame 1); keep subject and background stable so frames read as one shot.
- Quote literal in-image text with hierarchy/placement. For edits, say **change only X; preserve everything else**, identify each reference's job, and prefer one-change iterations.

### Nano Banana 3 — conversational creative direction

```text
[Subject] + [action] + [location] + [composition] + [style]
Camera/viewpoint: ...
Lighting/materials: ...
Exact text: "..."
Keep unchanged: ...
```

- Start with a clear operation verb in positive, concrete language. State each reference's job and how they relate.
- For edits, separate what changes from what stays unchanged and repeat preservation rules on later turns. Quote exact visible copy with hierarchy, placement, and localization target.

### Seedream 5.5 / 5.0 Pro — design brief

```text
[DELIVERABLE FORMAT and ratio/use case]
Subject and setting: ...
Layout and spatial relationships: ...
Lighting, materials, and palette: ...
Exact visible copy: "..."
Keep exactly: ...
```

- Put format first, then subject, layout, light, exact text, and invariants; assign each reference a clear role (no vague pronouns).
- For iterative local edits on Seedream 5.5, change one thing per round on the previous output and name what stays. Describe realistic light, materials and skin plainly; avoid beauty-filter words.
- For a transparent background (logo, sticker, cutout, overlay), end the prompt with: `Output requirement: transparent background. Render only the subject on a fully transparent background (PNG with alpha channel), with no background scene, backdrop color or floor.` Without it, output is opaque.

### Midjourney — aesthetic visual phrase

```text
[subject], [medium], [environment], [lighting], [palette], [mood], [composition]
```

- Write pure English (non-English often causes garbled text watermarks) with concrete visual nouns/adjectives. Omit CLI flags (`--ar`, `--v`, `--hd`, `--stylize`, `--sref`, `--no`): pass ratio, resolution, and reference roles through task fields.
- Defaults to `2k` (V8.1/V8.2); use `1k` only for quick/cheaper drafts. Each task returns four candidates—for 4 images create one task, not four.
- **Exact style match:** pass the artwork as `style_reference` and open with a 60–90 word English style paragraph (rendering/brushwork, shapes/edges, palette lights/shadows/accents, lighting direction/warmth/contrast, framing and mood—describe how it is painted, never its content, no artist/studio/franchise names), then 1–2 sentences of new content. Reuse the exact `style_reference` and style paragraph across a series. Use `reference_image` only when content/composition should carry over.
- Crop UI chrome, borders, letterboxing, watermarks, or text overlays out of a `style_reference` before uploading; if borders still appear, fix the reference and regenerate instead of cropping outputs.
- For isolated concept assets (characters, weapons, props, vehicles), add `solid grey background, concept art design` unless a setting is asked; never use a plain grey background for scenes, architecture, or interiors. Across subject types (e.g. armor → vehicle), translate the defining physical materials into the new object's structure alongside `style_reference`.

### Grok Imagine Image — concise scene direction

```text
[subject doing action] in [setting], [camera/framing], [lighting], [material/style]
```

- Standard (`grok-image`) for low-cost iteration; Quality (`grok-image-quality`) when final quality justifies the cost. For edits, attach the source image(s) and state the change directly.
