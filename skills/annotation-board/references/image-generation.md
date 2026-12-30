# Image generation and revision

Use `interpretation.annotationBindings`, its target objects, and related marks as the complete reference set. Image bindings share normalized spatial regions with video annotations but have no temporal semantics. Preserve each asset's SHA-256 and never silently swap the source.

1. Prepare `preparableAssetIds` with `prepare_renoise_whiteboard_references`.
2. Upload each binding's `authoritativeSourceAssetId` as the clean `reference_image` (`scope: "user"`) and `annotationGuideAssetId` as a second, hidden `reference_image` (`scope: "mask"`) when the routed model supports multiple image references.
3. Explicitly map the two responsibilities in the prompt: the authoritative image supplies all original pixels and composition; the guide supplies only the intended region and marks (visible annotation colors are not desired output pixels and not a binary mask).
4. Combine the authoritative intent instruction with normalized regions, arrows, shapes, pen marks, and local text notes, then run the standard Renoise estimate, approval preview, and `create_tasks` flow.
5. Return the generated result directly in the conversation (the board is input-only; do not backfill results onto the board or import unvalidated local paths).
