# Code-Built Video

Choose per shot or layer. Build when the result depends on exact geometry, timing, typography, data or a repeatable camera move. Use supplied footage or generation for performances, natural detail and locations when that fits the brief. A film can use both. Respect an explicit choice of medium or renderer.

## Choose a path

- **Three.js / WebGL** for procedural worlds, particles, shader effects, product orbits and spatial explainers with a controllable camera.
- **Blender** for modeled parts, rigs, contact, shadows, reflections, physical simulations and multiple angles on the same set. A simple gray model can settle staging before detailed work.
- **HTML/CSS, SVG or Canvas** for UI, charts, kinetic type and logos. Use a frame-driven page or the project's existing motion toolkit (such as HyperFrames). For mathematical construction and diagrams use Manim or ManimGX when available. Derive displayed values from the user's data.
- **The editor** for cuts, timing, captions, transforms, layering and mixing. Keep ordinary text and adjustments editable. Use a generator for the elements that need it.

Use the available editor, sandbox or local tools. If another agent builds the shot, give it the inputs, the motion and timing, what must stay fixed, and how the shot joins the cut. For a required engine, check that it runs before committing to the approach. If unavailable, explain the constraint and offer a viable alternative. Never replace a requested 3D move with a warped still or claim a render you didn't make.

## Stage the shot

- Start from the intended view. Block the subject, camera, light and the key poses. Set units, scale, axes, pivots and contact points once. Reuse the same geometry, materials and rig across shots. For a moving character, check proportions, joint limits, weight transfer and planted feet.
- For an exact product, prefer the supplied model and textures. Check dimensions, orientation, labels and silhouette against the reference. A single photo leaves hidden surfaces uncertain. If their accuracy matters, request the missing view or model, or frame the shot around known details.
- Pick a lens and camera path that reveal the important change. Check parallax, occlusion, clipping and contact shadows at the closest approach. Give each move a reason. Let the viewer see the result before the next cue.

## One clock for picture and sound

Use the project's size and frame rate. Give each shot a start frame and frame count. Record cuts, reveals, spoken cues and sound hits on the same timeline. Derive local time from frame index and fps. Use a fixed seed for randomness. Bake stateful simulations or step them from a known state before seeking. Test a frame twice with a different frame in between.

### Three.js and browser capture

1. Bundle matching versions of the renderer and its add-ons. Resolve fonts, textures, models and other dependencies before the first capture. Check the actual capture browser for a working WebGL2 context and render a lit test frame. Check for blank output and shader or asset errors.
2. Set the drawing buffer to the target pixel dimensions and update the camera projection for that aspect. In a capture tool such as `rn capture`, expose `window.renderFrame(i)`. Set transforms, animation mixers and shader uniforms from frame `i`, then draw that frame. Avoid wall clocks, timers, free-running CSS animations and incremental rotation. Capture only after drawing completes.
3. For slow software rendering, lower preview resolution and cap geometry, shadows and post-processing. Check one final-size frame before rendering the sequence. For an overlay, verify alpha against both light and dark backgrounds.

### Blender

1. Use the available Blender runtime (for example the sandbox's `bpy-python` for Python scripts). Resolve assets relative to the project and render to absolute output paths. Set the active camera, resolution percentage, frame rate and frame range explicitly. Blender includes the end frame, so N frames starting at 1 end at N.
2. Check poses and lighting with a low-resolution, low-sample preview. Budget for CPU unless GPU rendering is verified in this runtime. Test a representative frame for time, memory, noise, reflections and materials before scaling up. If the build lacks the selected denoiser, choose a supported one or disable denoising and check noise again.
3. Render long shots to numbered frames so interrupted work can resume. Reuse completed frames only if the scene and settings still match. Check for gaps before encoding at the project rate.

## Graphics and finishing

- Give each shot one focal point. Follow supplied brand colors, fonts and logos. For a 1080 px wide phone layout, start with 80 px side and 100 px vertical margins, 84 px headlines and 44 px supporting text. Adjust for platform controls and check at viewing size. Add contrast over busy footage.
- Reveal information in reading order. Hold a line long enough to read twice (roughly 0.4 seconds per word, at least 1.5 seconds for a title). Ease moves to suit their weight. Preserve direction across cuts unless the action motivates a change. Hold still when the viewer needs to read.
- For generated backgrounds, reserve space for exact text and ask for clean plates. Match the plate's framing, light, frame rate and perspective. Composite a transparent PNG sequence or alpha-capable video above it. Use the project editor for assembly, or ffmpeg for a standalone file.
- Use the user's track, generated audio or synthesized sound as appropriate. Place hits from the shared event times. Keep speech clear above music and check sync after encoding. For social video aim near −14 LUFS integrated unless the brief specifies another target. Respect intentional silence.

## Preview, revise and deliver

Make a cheap preview of the motion early. For a rough previs, stop at the requested fidelity. For final work, inspect the opening, key poses, cuts and last frame in context. Play through the hard moves for flicker, sliding, collisions and timing. Check spelling, data, branding, alpha edges and audio against the brief. If an issue persists after three correction passes, report it and stop retrying. Verify actual size, frame count, rate and duration with a media probe.

Keep each shot's source, editable parameters, asset references, dependency versions, seed and render recipe together. Record the entry point, inputs, frame range, rate, size and output so a later edit can reproduce the shot. In a Cut project keep the generator in `generators/<name>/`, render a new file into `assets/`, and place it on the MMK timeline. Keep temporary frames and caches out of the published source. For revisions, change the relevant inputs, render only affected shots, preserve the previous version and check the joins. Keep unchanged audio, text and trims in place.

**Example.** For a watch ad, use a supplied model to animate an exploded view in Blender. Time the snap back to a sound cue, cut to a live wrist shot, and keep the price as editable text. A price correction changes only the text. A different case finish requires a new 3D render.
