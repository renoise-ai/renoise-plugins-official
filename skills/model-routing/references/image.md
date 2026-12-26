# Image Routing

Prefer visible details over quality tags. Use an editor for exact crops and logos. See `real-people.md` for likeness.

| Task | Prefer | Prompt direction |
|---|---|---|
| Anime, manga, or illustration from scratch | `mj-niji-8` | Lead with pose and silhouette. Four candidates per task. |
| Another non-photoreal style the user names or supplies | `mj-v8.2` | Use `style_reference` for the look, `reference_image` for content. “Night ferry, indigo gouache, amber cabin lights.” |
| Photorealistic image, cinematic ones included, transparent PNG or iterative photo edits | `seedream-5-5` (live default) | Describe light on material. “侧窗光掠过磨砂玻璃，瓶沿透出一线暖光。” For alpha use the live suffix. |
| Ads, posters, packaging, UI, diagrams, precise copy or a peak-quality final layout | `gpt-image-2.6-sunburst` | Use `gpt-image-2.6-sunburst` for any generic GPT Image request. “Top left, bold ‘Field Notes’. Below, smaller ‘May 12’.” Flare (`gpt-image-2.6-flare`) is the fast, cheaper variant. |
| Character sheet, turnaround or expression sheet | `gpt-image-2.6-sunburst` | List views in order at a shared scale. Attach the design. |
| Long on-image text, e-commerce detail pages or 8K | `kling-image-4.0` | Number panels for a series. Order sections top to bottom for ecommerce. Edits redraw the image. |
| Changing one thing in a finished image | `nano-banana-3` | “In @material:101 change only the cap to black. Keep the label, shape and reflections.” |
| Composite, new pose or extreme ratio | `nano-banana-3` | “Place the stool from @material:101 under the desk in @material:102. Match scale and shadows.” For complex composites use `thinkingLevel` high. |
| Animated GIF | `gpt-image-2.6-sunburst` with `outputFormat: "gif"` | Return to the opening pose. Keep the background still. Flare also supports GIF. |
| Dense multilingual menus and diagrams | `qwen-image-3.0` or `qwen-image-3.0-pro` | Quote each block in reading order. |
