# Image Routing

Pick the most specific row that fits; for a real person from a user photo, also read `references/real-people.md`.

| Task | Prefer | Why |
|---|---|---|
| Exact text, UI, diagrams, ads, packaging, compositing, or peak T2I quality | `gpt-image-2.6-sunburst` | Default GPT Image model (route any generic GPT Image request to GPT Image 2.6 Sunburst; use Flare (`gpt-image-2.6-flare`) only when explicitly requested). No mask inpainting on either variant. |
| Animated GIF (loops, stickers, reactions, simple motion) | `gpt-image-2.6-sunburst` with `outputFormat: "gif"` | Only live GIF model; pick `gifSize`, `frameCount`, `frameDurationMs` from live contract (no resolution/ratio/mask; up to 16 ref images). |
| General photorealistic/commercial image (product, invented portrait, lifestyle), iterative local edits, or transparent PNG | `seedream-5-5` (live default) | Realistic light/materials/skin, steady unedited regions across edits, accurate dense text, and alpha output at ~half the cost of GPT Image / Nano Banana. Use `gpt-image-2.6-sunburst` when peak quality beats cost; watch hands/anatomy/eyeglasses. |
| Fast low-cost drafts | `grok-image` | Cheapest tier for quick exploration; move chosen direction to a specialist for finals. |
| Extreme ratios (1:4–8:1), multi-ref reasoning, multilingual localization, or Google-family work | `nano-banana-3` | Balances quality, latency, text, multi-reference reasoning, and wide aspect ratios. |
| Stylized art direction, editorial mood, concept art | `mj-v8.2` | Strongest aesthetic prior. |
| Exact visual style of a supplied image across a series | `mj-v8.2` (`style_reference` + written style paragraph) | Holds rendering/palette more faithfully than other models; the written paragraph prevents drift to generic realism. |
| xAI image request | `grok-image` (drafts) / `grok-image-quality` (finals) | Direct natural-language generation and editing. |

## Provider Quirks & Prompt Formats

- **GPT Image 2.6 (`sunburst` / `flare`):** Handles structured labeled briefs well for complex layouts/text; quote exact copy with placement/hierarchy. For edits, state **change only X; preserve everything else** and iterate one change at a time (neither variant has mask inpainting). For GIFs, describe the motion path returning cleanly to frame 1 while keeping background stable.
- **Nano Banana 3:** Direct natural language starting with the operation verb; state each reference's role and repeat unchanged invariants across multi-turn edits.
- **Seedream 5.5 / 5.0 Pro:** Lead with deliverable format and ratio, then subject/layout/lighting/exact copy/invariants; change one thing per edit round on the previous output. For a transparent PNG (logo, sticker, cutout), end the prompt with `Output requirement: transparent background. Render only the subject on a fully transparent background (PNG with alpha channel), with no background scene, backdrop color or floor.`—without it, output is opaque.
- **Midjourney (`mj-v8.2`):**
  - Pure English only (non-English often triggers garbled text watermarks); omit CLI flags (`--ar`, `--v`, `--hd`, `--stylize`, `--sref`, `--no`)—pass ratio, resolution, and reference roles via task fields.
  - Defaults to `2k` (use `1k` only for cheap drafts); **one task returns 4 candidates** (create 1 task for 4 images, not 4).
  - **Style matching:** pass the artwork as `style_reference` (crop out UI chrome, borders, watermarks, or letterboxing first—MJ copies frames too; if borders appear, fix the ref and regenerate rather than cropping outputs) and open with a 60–90 word English style paragraph describing *how* it is painted (medium/brushwork, edges, lights/shadows/accents palette, lighting direction/warmth/contrast, mood—never its subject or artist/studio/franchise names), then 1–2 sentences of new content. Reuse the exact `style_reference` and style paragraph across a series. Use `reference_image` only when copying content/composition.
  - Isolated concept assets (characters/props/vehicles): add `solid grey background, concept art design` unless a setting is requested (never for scenes/interiors). Across subject types, translate key physical materials into the new object's structure alongside `style_reference`.
- **Grok Imagine Image:** Concise scene description; attach source image(s) and state the edit directly.
