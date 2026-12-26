# Image Routing

Honor the named model or approved plan. Check live capabilities, costs and available roles. Decide whether the user wants to keep this image, carry a subject into a new composition or borrow only the look. For a real person also read `references/real-people.md`.

- **Edit the original.** Attach the approved base as `reference_image`. “In @material:101 change only the blue cap to matte black. Keep the printed label, bottle shape, crop and reflections.” Check the label against the source. For a simple crop, resize or exact overlay, use an editor.
- **Compose from references.** “Use @material:101 as the room. Place the chair from @material:102 beside the window at table height. Match the shadows falling left.” Keep only references with a distinct purpose.
- **Borrow the look.** Use `style_reference` only where supported. Describe the new subject, then add a few visual cues if needed. For a specific product or face use a content reference and verify the result.

| Task | Prefer | Why |
|---|---|---|
| Anime, manga, cel-shaded or illustrated image, with no supplied or approved image it must match | `mj-niji-8` | Midjourney's anime and illustration model; 4 candidates per task. |
| Another non-photoreal style the user names, concept directions or a new subject in a supplied style | `mj-v8.2` | Four candidates for exploration. Use `style_reference` for medium and palette. |
| Photorealistic image, cinematic ones included, transparent PNG or iterative photo edits | `seedream-5-5` (live default) | Start with layout, light and materials. Compare successive edits with the original, especially faces, hands and small text. |
| Ads, posters, packaging, UI, diagrams, precise copy or a peak-quality final layout | `gpt-image-2.6-sunburst` | Use `gpt-image-2.6-sunburst` for any generic GPT Image request and for edits with complex layout or text constraints. Flare (`gpt-image-2.6-flare`) is the fast, cheaper variant for drafts or named requests. |
| Character sheet, turnaround or expression sheet | `gpt-image-2.6-sunburst` | Specify views, order and shared proportions. Attach the approved design. |
| Long on-image text, e-commerce detail pages or 8K | `kling-image-4.0` | Use separate text blocks in reading order. Edits redraw the whole image. |
| Changing one thing in a finished image while protecting the rest (object, color, translation) | `nano-banana-3` | Name the target and unchanged details. If a sequence drifts, return to the last approved base and original reference. |
| New image that must keep several settled references together in one scene (locked character + location + product), a real person re-posed or put in a template, or extreme ratios | `nano-banana-3` | Check identity against the originals. State the scene's light direction and contrast. |
| Animated GIF (loops, stickers, reactions, simple motion) | `gpt-image-2.6-sunburst` with `outputFormat: "gif"` | Flare also supports GIF when requested. Use live loop controls. Describe a motion that returns to the initial pose. |

## Provider Quirks & Prompt Formats

- **Nano Banana 3.** Lead with the edit and its location. Use `thinkingLevel` high for complex composites if available. Higher output resolution cannot recover a lost face or logo.
- **Seedream 5.5.** For transparent PNG copy the required suffix from its live guidance. Check the alpha channel.
- **GPT Image 2.6.** Quote exact copy with placement and hierarchy. For edits specify the target and protected regions.
- **Kling Image 4.0.** Use `imageCount` alone for alternatives. Add `imageMode: "series"` for related panels described in order. For one long product page use `imageMode: "ecommerce"` with product photos.
- **Qwen-Image.** For named requests use `qwen-image-3.0` or the requested Pro tier `qwen-image-3.0-pro`. Quote multilingual text verbatim in reading order. Assign each reference a separate job.
- **Midjourney (`mj-v8.2`, `mj-niji-8`).**
  - Use a concise English description. Set ratio, resolution and roles in task fields. Omit CLI flags.
  - Choose one candidate before precise edits or a turnaround. Reuse `style_reference` to carry the medium and palette, e.g. “A night ferry crossing a quiet bay, indigo gouache, warm cabin lights.” Use `reference_image` to guide content or composition.
