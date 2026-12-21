# Audio Routing — Music

| Task | Prefer | Why |
|---|---|---|
| Any music: songs, instrumentals, score cues or beds | `suno-v6` | Custom mode takes lyrics and approximate `durationSec` (10–360s). Check both takes for voice, tempo and instruments. Set exact cue boundaries in the edit. |
| Music guided by an image or Lyria by name | `lyria-pro` | Optional image, up to about 3 minutes. Verify actual length and vocal content. |
| Sung-lyrics song when Suno's two takes miss and another voice is wanted | `mureka-song-9` | Lyrics-first: composes around the given lyrics and tends to run long. Dedicated sung-lyrics model (~2.5–3 min fixed): lyrics in `lyrics`, style in `prompt`. |
| Re-sing/re-arrange a user-supplied track keeping melody | `suno-v6-cover` | Takes track as one reference audio; two takes per task. |
| Continue a user-supplied track from a timestamp | `suno-v6-extend` | Returns whole song (source up to `continueAtSec` + continuation); two takes. |
| Add backing arrangement to a user vocal/instrument recording | `suno-v6-accompaniment` | Builds band around the recording; two takes. |
| Rewrite one section of a user-supplied track between timestamps | `suno-v6-replace-section` | Regenerates `song.startSec`–`song.endSec`; returns **only the new section** (usually somewhat longer than the range), not the whole song—tell the user before submitting; two takes. |

## Provider Quirks

- **Suno V6:**
  - Always set `song.mode` (except Extend and Replace Section, which take none). `inspiration`: prompt describes the song; lyrics/title/length are rejected. `custom`: full lyrics with `[Verse]`/`[Chorus]` tags in `lyrics`, style only in `prompt` (lyrics required unless `song.instrumental: true`).
  - Show both takes. Each task gives two different songs (output 0 and output 1). If both miss the same cue, edit the closest take or change the arrangement before another paid attempt.
  - Video music beds: custom mode + `song.instrumental: true` + `song.durationSec` near edit length, then trim in the edit (inspiration runs ~2–4 min).
  - Source-track modes (Cover, Extend, Accompaniment, Replace Section) require one authorized track (<8 min), never a released commercial song. Replace Section takes `song.startSec`/`song.endSec` in seconds (convert "0:30–0:45" → 30, 45), no `song.mode` or `gender`, style in `prompt`, and only the new section's words in `lyrics`.
  - Set `gender` when asked (leaving it out lets the model choose); keep `song.version: "v6"` unless named otherwise; describe genre/era/instruments rather than named artists.
- **Lyria 3 Pro:** State **instrumental** explicitly when no vocals are wanted; no duration param (give approximate length in prompt and size lyrics to match); label sections `[Intro]`–`[Outro]`; no named-artist imitation.
- **Mureka Song 9:** Full tagged lyrics in `lyrics` (not `prompt`), sized for ~2.5–3 min fixed length; set gender only when it matters.
