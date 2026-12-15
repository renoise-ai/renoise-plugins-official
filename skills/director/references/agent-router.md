# Director Craft Router (Renoise Agent)

Load only the craft file needed for this request—do not load every file.

| Request | Load |
|---|---|
| Multiple controlled variants from one source video / video fission | `video-fission` skill |
| Reference-video remake / 复刻 / 剪同款 / 换脸 | `video-remake` skill |
| Three.js, Blender, 3D staging/product/simulation, text, charts, maps, UI/app demo, logo reveal, slideshow, explainer, or code-built layers (titles, data, end cards) | `references/code-built-video.md` |
| Live-action product ad, brand film, TVC, UGC, presenter / 口播 / 带货 / 测评 | `references/commercial.md` (prefer `promo-video` / `ai-avatar` if search offers one) |
| Narrative, drama, comedy, short film, short drama, montage, MV, adaptation, or standalone storyboard / shot list | `workflows/narrative.md` |

- Original piece concept / anti-AI-slop check: `references/creative-direction.md`
- Cross-model generation film craft: `references/prompt-craft.md`
- Before choosing a model or writing prompts, load `model-routing` + only its active modality file (`references/image.md`, `references/video.md`, `references/audio-music.md`, `references/audio-speech.md`, plus `references/real-people.md` for real-person photos).
