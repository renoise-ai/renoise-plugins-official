# Director Craft Router (Renoise Agent)

- **Controlled variants from one source / video fission** → load `video-fission`.
- **Reference-video remake / 复刻 / 剪同款 / 换脸** → load `video-remake`.
- **3D (Three.js, Blender), exact text/UI/charts/logos, motion graphics, or code-built layers** → load `references/code-built-video.md`.
- **Dedicated workflows** (`promo-video`, `ai-avatar`, `talking-head-editor`) → prefer them via `search_skills` when they fit.
- **Generation** → load `model-routing` + only its active modality file (`references/image.md`, `references/video.md`, `references/audio-music.md`, `references/audio-speech.md`, plus `references/real-people.md` for real-person photos).

Multi-shot generation realities: text alone drifts, so for any character across 2+ shots load `renoise-character-turnaround` before making a character sheet, then reuse that one sheet in every shot (real person from a photo: follow `references/real-people.md` in `model-routing` instead); prepend one consistent style/camera/grade line to every segment; never crop video first frames from a storyboard sheet (generate one per shot); set brand logos and exact text in code.
