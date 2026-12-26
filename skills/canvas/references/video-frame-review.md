# Video-frame review and source-video edit contract

An extracted frame with `sourceVideoAssetId`, `sourceVideoSha256`, and `sourceTimeMs` is a time-localized edit of that source video by default—the source video remains authoritative for duration, audio, timing, camera, composition, and all unannotated portions, while annotated frame PNGs explain what to change.

## Temporal Semantics

- Prepare both the source video and annotated frames via `interpretation.preparableAssetIds`. Do not route same-video timestamp frames as standalone image-to-video, first/last-frame interpolation, or a new short clip unless the user explicitly asks ("生成新片段", "首尾帧插值", etc.).
- `videoEditContexts[].annotatedTimeMs` and `candidateBoundsMs` are anchors, not a confirmed interval (`annotationBoundsMs` stays null until resolved):
  - **One continuous action/transformation** linked across frames → promote `candidateBoundsMs` to the bounded edit interval.
  - **Independent changes** → keep as separate local anchors without rewriting unmentioned time between them.
  - **Tracking / "replace all appearances"** → analyze the source video first and bind regions to the subject over time; ask one focused question only if bounded interval vs. tracking samples materially changes output, model, or price.
- **Single annotated timestamp:** still source-video editing. Use any supplied textual range; ask for a missing temporal boundary only when it materially affects routing, cost, or output.

## Upload, Task Contract, and Seedance Time Adapter

- Choose a model that explicitly supports source editing with the precomputed task defaults. A model accepting only motion references cannot do this. If none exists, stop and explain instead of substituting endpoint-frame generation.
- Upload the source video as `reference_video` (`scope: "user"`) and each annotation guide as `reference_image` (`scope: "mask"`) when the model takes extra image refs, stating that visible marks are location instructions that must not appear in the output. Preserve reference order.
- Pass the precomputed `videoEditContexts[].taskDefaults` (`duration: -1`, `ratio: "adaptive"`), the resolution, and `references` `[{ source: reference_video }, { annotated frame: reference_image }]`—estimate by passing that exact task in `estimate_cost` `tasks` (source length sets the price), then create with `create_tasks` using the task `estimate_cost` returned.
- **Seedance edit trigger:** append `videoEditContexts[].seedanceEdit.editTrigger` (`[Edit the video as instructed above]`) at the end of the final prompt unless already present (the source-video edit trigger paired with `duration: -1`; do not append it to forward/backward extension or ordinary reference generation prompts).
- **Seedance 2.5-only time adapter:** after routing specifically to `seedance-2.5-byteplus` / `sd-2.5`, use the precomputed `annotationBindings[].seedanceTimeToken` (integer-second `floor(sourceTimeMs / 1000)`, e.g. `@material:42 [4s]`) and `videoEditContexts[].seedanceEdit.candidateRangeToken` (e.g. `[0s-4s]`) for a confirmed continuous interval—never calculate timestamps by hand or send `00:04.195`. Keep it idempotent. Do not apply this normalization to any other image or video model.
