# Image Routing

For an edit name the change and protected details. For a composite give each reference one job. Use an editor for an exact crop or logo. For real people see `real-people.md`.

| Task | Prefer | Why |
|---|---|---|
| Anime, manga, cel-shaded or illustrated image, with no supplied or approved image it must match | `mj-niji-8` | Midjourney's anime and illustration model; 4 candidates per task. |
| Another non-photoreal style the user names, concept directions or a new subject in a supplied style | `mj-v8.2` | Use `style_reference` for medium and palette, `reference_image` for content. Keep the English description concise. |
| Photorealistic image, cinematic ones included, transparent PNG or iterative photo edits | `seedream-5-5` (live default) | Start from the approved base. For alpha use the exact suffix from live guidance. |
| Ads, posters, packaging, UI, diagrams, precise copy or a peak-quality final layout | `gpt-image-2.6-sunburst` | Use `gpt-image-2.6-sunburst` for any generic GPT Image request. Quote exact copy with placement. Flare (`gpt-image-2.6-flare`) is the fast, cheaper variant for drafts or named requests. |
| Character sheet, turnaround or expression sheet | `gpt-image-2.6-sunburst` | Specify views, order and shared proportions. Attach the approved design. |
| Long on-image text, e-commerce detail pages or 8K | `kling-image-4.0` | Independent alternatives explore designs. Series preserves continuity. Ecommerce makes one long page. Edits redraw the whole image. |
| Changing one thing in a finished image while protecting the rest (object, color, translation) | `nano-banana-3` | “In @material:101 change only the cap to black. Keep the label, shape and reflections.” |
| New image that must keep several settled references together in one scene (locked character + location + product), a real person re-posed or put in a template, or extreme ratios | `nano-banana-3` | Use `thinkingLevel` high for complex composites. Check identity and light direction. |
| Animated GIF (loops, stickers, reactions, simple motion) | `gpt-image-2.6-sunburst` with `outputFormat: "gif"` | Flare also supports GIF when requested. Use live loop controls. Describe a motion that returns to the initial pose. |
| Named multilingual layouts | `qwen-image-3.0` or `qwen-image-3.0-pro` | Quote each block in reading order. |
