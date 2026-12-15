# Measured Remake — Part 1: Measure and Plan

The shell route of `video-remake` for sources longer than one generation, multi-cut/multi-scene films, overlaid text/UI, multi-subject continuity, or frame/beat-exact timing. Follow `SKILL.md` for source policy, language, moderation, and linked sources. Once slots and keyframes are approved here, continue in `references/measured-build.md`.

Each shot is measured and given one route:

| Route | For | How it is made |
|---|---|---|
| `generate` | camera, people, products, scenes in motion | video model in multi-shot **units** carrying their own source clip; long shots split into parts |
| `code` | titles, cards, UI, charts, screen recordings | code (or user's file); never redrawn by a video model |
| `still` | held photo or pan/zoom over one | one image moved locally with measured zoom/pan |
| `keep` | footage the user owns and keeps as-is | cut from source |

## Where It Runs

- **Renoise sandbox (`sandbox` tool, Director Mode subscription):** Linux with ffmpeg, `rn` (renoise-kit), Python, numpy, OpenCV, Pillow. Check `get_account` (`commerce.sandbox: true`), read `~/TOOLBOX.md` first, and work in `~/projects/<yyyy-mm-dd>-remake-<slug>/`. Run jobs >45s (`analyze.py`, `check_units.py`, `build_edit.py --render`) in the background (cap CPUs with `--jobs N` if needed). When the host pushes job completions, end the turn or do parallel work; otherwise poll `.exit` every 2s up to ~100s and read the log tail—never sleep a fixed time.
- **Local shell:** run `python3 <skill>/scripts/doctor.py` first and install missing items.
- **No shell / no sandbox:** use `SKILL.md`'s single-generation route. Never ask the user for sandbox paths or to run commands.

Minimize waiting rounds: batch all keyframes together, all units together, and all failing unit retries together; combine sequential shell steps into one call.

## Phase 1 — Measure and Look

1. **Fetch source.** Use `download_results` in the project folder; run `python3 <skill>/scripts/doctor.py` once per sandbox.
2. **Measure (background).** Run `python3 <skill>/scripts/analyze.py src.mp4 -o an` (uses `rn shots`, renoise-kit ≥0.7). Writes `an/analysis.json` (shots, routes, transitions, speed, beat alignment, `open_frame`), `an/storyboard.jpg`, `an/shots/` (first/mid/last + contact sheets + `open/`), and `an/review.json`. Add `--text` when titles/captions exist to produce `an/overlays_draft.json` (~2s per video second).
3. **Analyze.** Run `analyze_media` in template/video mode on the source for content, subjects, dialogue, music, and mood. Stop if unavailable.
4. **Look, then reconcile.**
   - Inspect `storyboard.jpg` and contact sheets for every shot marked `?` or doubtful route before trusting analysis text.
   - Measurements in `analysis.json` win on cut points, durations, and transitions.
   - `code` = text/UI/charts/cards/screens only (3D/flat-shaded moving scenes are `generate`); `still` = static image with zero internal motion; `keep` = user-owned unchanged footage.
5. **Fill `an/review.json`.** Under `shots` (by shot number), set only overrides/additions: `route`, `description`, `prompt` (English prompt for **this shot alone**, no shared style), `image_prompt` (stills), `supply` (user-supplied files). Top level: `cast` (recurring characters/products/props + shared style) and `overlays` (`{"t0","t1","text","x","y","size","color","outline","box"}` in frame fractions / hex; take geometry/colors from `overlays_draft.json` and words from frames—keep in-scene text like signs/packaging inside the shot prompt).

## Phase 2 — Plan, Slots, and Keyframes

1. **Models.** Via `model-routing` and `list_models`, pick a video model supporting `reference_video` + slot images (note min/max duration, multi-shot hard-cut ability, and first-frame + ref-video compatibility) and an image model that edits a frame with references.
2. **Units.** Run `python3 <skill>/scripts/plan_units.py an --max <longest s> --min <shortest s> [--multi-shot] --cut`. Groups same-scene generated shots (≤8–10s hard cuts per unit), splits long shots, cuts unit source clips into `an/remake/units/`, exports opening frames to `an/remake/keyframes/`, and writes `an/remake/plan.json` & `plan.md` (including transition overlaps, pace, and beat cuts). Re-run after any `review.json` edit. If `single_generation: true`, one unit covers the whole source.
3. **Slots.** Map each replaceable element in `cast` (user material → confirmed library → generated slot image; never by filename alone). Reuse the same slot material across all units.
4. **Plan, audio, and cost.** Present in the user's language: source summary, `plan.md` table, route overrides, slot mapping and user supplies, overlay lines, audio plan, chosen models, full live estimate (slots + keyframes + units + 1 retry allowance per unit) and balance.
   - **Audio plan:** keep per-unit sound by default. For multi-unit music-driven films, mute units and lay one continuous music bed (user track or `model-routing` music; use source track only if user-owned) so music doesn't restart at boundaries; dialogue units keep generated speech; `build_edit.py --music` snaps beat cuts to the new bed.
   - Keep task/material IDs in the conversation to resume safely without double-charging (never store secrets, signed URLs, or host paths).
5. **Generate slots (review checkpoint 1).** Generate missing slot images in one batch, register each approved material once, and let the user swap or redo any slot.
6. **Keyframes (review checkpoint 2).** Every generated shot (each split part) and still opens on a keyframe: its `plan.json` `source_frame` edited with the slotted elements, keeping framing/pose/camera/light/set and removing overlaid text. Register each source frame once, generate all keyframes in one batch, and list them in `keyframes.json` (`{"7": "kf/kf_7.png"}`).
   - Set `"keyframe": false` in `review.json` for unchanged shots and for every shot of a **person-swap unit** (only change is a real person from user photos—edited directly from its source clip in Part 2, never redrawn by an image model).
   - Run `python3 <skill>/scripts/keyframes.py an keyframes.json` to draw source|keyframe pairs (`an/remake/keyframes/sheet*.jpg`) and get approval before generating video.

When slots and keyframes are approved, read `references/measured-build.md` for Phases 3–4.
