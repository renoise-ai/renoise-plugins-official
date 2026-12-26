# Image Routing

Honor the named model or approved plan. Check live capabilities, costs and available roles. Decide whether the user wants to keep this image, carry a subject into a new composition or borrow only the look. For a real person also read `references/real-people.md`.

- **Edit the original.** Attach the approved base as `reference_image`. “In @material:101 change only the blue cap to matte black. Keep the printed label, bottle shape, crop and reflections.” Check the label against the source. For a simple crop, resize or exact overlay, use an editor.
- **Compose from references.** “Use @material:101 as the room. Place the chair from @material:102 beside the window at table height. Match the shadows falling left.” Keep only references with a distinct purpose.
- **Borrow the look.** Use `style_reference` only where supported. Describe the new subject, then add a few visual cues if needed. For an exact product or face use a content reference and a model that supports it.

| Task | Prefer | Why |
|---|---|---|
| Anime, manga, cel-shaded or illustrated image, with no supplied or approved image it must match | `mj-niji-8` | Midjourney's anime and illustration model; 4 candidates per task. |
| Another non-photoreal style the user names, concept directions or a new subject in a supplied style | `mj-v8.2` | Four candidates for exploration. Use `style_reference` for medium and palette. |
| Photorealistic image, cinematic ones included, transparent PNG or iterative image edits | `seedream-5-5` (live default) | Start with layout, light and materials. Compare successive edits with the original, especially faces, hands and small text. |
| Ads, posters, packaging, UI, diagrams, precise copy or a peak-quality final | `gpt-image-2.6-sunburst` | Use `gpt-image-2.6-sunburst` for any generic GPT Image request and for edits with complex layout or text constraints. Flare (`gpt-image-2.6-flare`) is the fast, cheaper variant for drafts or named requests. |
| Character sheet, turnaround or expression sheet | `gpt-image-2.6-sunburst` | Specify views, order and shared proportions. Attach the approved design. |
| Long on-image text (up to ~2,000 characters, 7 languages), e-commerce detail pages, or native 8K | `kling-image-4.0` | Long, precise typography. Edits redraw the whole image, so photo or face edits that must keep everything else suit `nano-banana-3` or `seedream-5-5`. |
| Changing one thing in a finished image (object, color, translation) | `nano-banana-3` | Name the target and unchanged details. If a sequence drifts, return to the last approved base and original reference. |
| New image that must keep several settled references together in one scene (locked character + location + product), a real person re-posed or put in a template, or extreme ratios (1:4–8:1) | `nano-banana-3` | Up to 14 reference images (keep character refs ≤4), check identity against the original. Light on people can come out flat and frontal, so state the scene's light direction, color and contrast. |
| Animated GIF (loops, stickers, reactions, simple motion) | `gpt-image-2.6-sunburst` with `outputFormat: "gif"` | Flare also supports GIF when requested. Pick `gifSize`, `frameCount`, `frameDurationMs` from live contract (no resolution/ratio/mask; up to 16 ref images). |

## Provider Quirks & Prompt Formats

- **Nano Banana 3 (`nano-banana-3`):** Direct natural language starting with the operation verb; state each reference's role (up to 14 refs, ≤4 character refs) and repeat unchanged invariants across multi-turn edits. `1k`/`2k` are native, `4k`/`8k` upscaled. Set `thinkingLevel` (free, default `medium`): `high` for precise multi-reference compositing, `minimal` for fast drafts; `high` with `4k`/`8k` can take several minutes, and `8k` suits 8K or print-size requests. Verified alpha PNGs come from `seedream-5-5`; Nano Banana 3's transparency is unverified here.
- **Seedream 5.5 / 5.0 Pro:** Lead with deliverable format and ratio, then subject/layout/lighting/exact copy/invariants; change one thing per edit round on the previous output. For a transparent PNG, end the prompt with `Output requirement: transparent background. Render only the subject on a fully transparent background (PNG with alpha channel), with no background scene, backdrop color or floor.`—without it, output is opaque.
- **GPT Image 2.6 (`sunburst` / `flare`):** Handles structured labeled briefs for complex layouts/text; quote exact copy with placement/hierarchy. For edits, state **change only X and preserve the rest** and iterate one change at a time (there is no mask input here). For GIFs, describe the motion path returning cleanly to frame 1 while keeping background stable.
- **Kling Image 4.0.** Quote long text by block with position and reading order. Use `imageCount` alone for alternatives. Add `imageMode: "series"` for related panels described in order. For one long product page use `imageMode: "ecommerce"` with 1–3 product photos and live `imageLength`, omit ratio. Check price and count before submitting.
- **Qwen-Image.** For named requests use `qwen-image-3.0` or the requested Pro tier `qwen-image-3.0-pro`. Quote multilingual text verbatim in reading order. Give each of up to three image references a separate job.
- **Midjourney (`mj-v8.2`, `mj-niji-8`).
  - Use a concise English description. Set ratio, resolution and roles in task fields. Omit CLI flags.
  - Defaults to `2k` (`1k` suits cheap drafts); **one task returns 4 candidates** (create 1 task for 4 images, not 4). At most 4 references. Once a candidate is chosen, move precise edits, turnarounds and multi-reference scenes to the rows above.
  - **Style matching.** Attach the artwork as `style_reference` and start simply, e.g. “A night ferry crossing a quiet bay, indigo gouache, warm cabin lights.” Add only missing cues. Reuse the style sample across the series. Use `reference_image` for content or composition.
  - Isolated concept assets (characters/props/vehicles): add `solid grey background, concept art design` unless a setting is requested (scenes and interiors keep their setting). Across subject types, translate key physical materials into the new object's structure alongside `style_reference`.
