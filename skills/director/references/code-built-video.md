# Code-Built Video

Build a shot or layer in code when accuracy depends on exact geometry, timing, typography, data, or a repeatable camera move; combine freely with generated or supplied footage. Respect any medium or renderer the user names.

## Engines

- **Three.js / WebGL:** procedural worlds, particles, shaders, product orbits, spatial explainers.
- **Blender:** modeled parts, rigs, contact shadows, reflections, physical simulations, multi-angle sets.
- **HTML/CSS, SVG, Canvas** (frame-driven page or project motion toolkit like HyperFrames) for UI, charts, kinetic type, logos; **Manim / ManimGX** for math diagrams when installed.
- **Editor / MMK:** cuts, timing, captions, transforms, layering, and mixing—keep ordinary text and trims editable.

Verify a required engine runs before committing to it; if unavailable, explain the constraint and offer an alternative. Do not fake a requested 3D move with a warped still.

## Deterministic Timeline & Capture

Drive picture and sound from one project size, frame rate, and frame index (local time from `frame / fps`, fixed random seed, baked or stepped stateful simulations). Seek-test non-sequential frames to confirm determinism.

### Three.js / Browser Capture

1. Bundle matching renderer/addon versions and resolve all fonts, textures, and models locally before capture. Verify a working WebGL2 context in the capture browser on one lit test frame (check for blank output or shader/asset errors).
2. Set the drawing buffer to exact target pixels and update camera aspect. For capture tools such as `rn capture`, expose `window.renderFrame(i)`: set transforms, mixers, and uniforms purely from `i`, then draw—avoid wall clocks, timers, CSS animations, and incremental state. Verify overlay alpha on both light and dark backgrounds.
3. On slow software rendering, iterate at lower preview resolution/geometry before one full-size check frame.

### Blender

1. Use the available runtime (e.g. sandbox `bpy-python`), resolve assets relative to the project, and render to absolute output paths. Set active camera, resolution percentage, fps, and frame range explicitly (Blender's end frame is inclusive: `N` frames starting at 1 end at `N`).
2. Preview at low resolution/samples first; assume CPU unless GPU is verified. If the build lacks the chosen denoiser, switch to a supported one or disable it and check noise.
3. Render long shots to numbered frames so interrupted runs resume cleanly; check for frame gaps before encoding.

## Layout, Compositing, and Project Layout

- **Phone 1080 px layout starting point:** ~80 px side / 100 px vertical margins, ~84 px headlines, ~44 px supporting text; adjust for platform UI chrome and hold text long enough to read (~0.4 s/word, ≥1.5 s for titles).
- **Over generated plates:** reserve space and generate clean plates; match framing, light, fps, and perspective, then composite transparent PNG sequences or alpha video above them.
- **Audio mix:** target ~−14 LUFS integrated for social video unless briefed otherwise; keep speech clear above music.
- **Reproducible source:** keep each generator's source, parameters, asset refs, seed, and render recipe together. In a Cut project, place generators in `generators/<name>/`, render outputs into `assets/`, and assemble on the MMK timeline (keep temporary frames/caches out of source). On revisions, re-render only affected shots and verify output dimensions, fps, and duration with a media probe; stop and report if a defect persists after three targeted fixes.
