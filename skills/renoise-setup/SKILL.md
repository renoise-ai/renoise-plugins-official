---
name: renoise-setup
description: >
  Set up, update, or diagnose Renoise on any agent host. Use when the user asks to install,
  upgrade, configure, connect, log in, check dependencies, connect the Renoise tools, enable
  the Renoise CLI, or fix missing RENOISE_API_KEY, mmk, ffmpeg, yt-dlp, or optional rn.
metadata:
  author: renoise
  version: 1.1.0
  category: setup
  tags: [setup, install, authentication, dependencies, renoise]
---

# Renoise Setup — Cross-Harness

Host-neutral setup flow. Do not assume Claude Code, Codex, OpenClaw, or a specific config directory. Resolve `<PLUGIN_ROOT>` as two directories above this skill's directory.

Another Renoise workflow may invoke this setup automatically when preflight fails. Diagnose and preview immediately, then return to the original request after readiness is restored; do not make the user manually select **Setup / Account**.

Never ask the user to paste an API key into chat. Never install software, move binaries, edit `PATH`, or change host configuration without explicit confirmation.

## 0. Plugin copy freshness

Check whether **this installed plugin** is behind the latest public release:

```text
node "<PLUGIN_ROOT>/skills/renoise-setup/scripts/check-plugin.mjs"
```

- exit `0` — current (or newer than latest); continue
- exit `2` — print the script's host-specific upgrade commands and **stop** until the user updates/reinstalls the plugin and restarts the host; do not claim new plugin behavior is already active
- exit `1` — network/API failure; warn once and continue setup

Plugin installs are owned by each host marketplace; this check only guides the user.

## 1. Connect the Renoise Tools

Every Renoise operation in a conversation (models, estimates, generation, uploads, analysis, results) goes through the Renoise MCP server at `https://renoise.ai/api/public/mcp`. Connecting it is the only step generation needs. The user signs in once in the browser (OAuth); never ask for an API key.

| Host | How it connects |
|---|---|
| Claude Code | The plugin declares the `renoise` server. If it shows "Needs authentication", ask the user to run `/mcp`, choose `plugin:renoise:renoise`, and authenticate in the browser. |
| Codex / ChatGPT Desktop | The marketplace plugin declares the `renoise` server at the URL above. (The directory listing points to `/api/public/mcp/chatgpt` without the sandbox; if that is installed, ask the user to install the marketplace plugin.) Ask the user to connect from plugin settings or approve the prompt, keep the app open until the browser confirms, then start a new conversation. |
| Codex CLI | Authorize when Codex asks, or have the user run `codex mcp login renoise` in their own terminal. |
| Claude Desktop (Cowork) / claude.ai | Ask the user to add/connect the Renoise connector in Settings → Connectors (URL above), then start a new conversation. There is no `/mcp` here. |
| OpenClaw | Ask before editing host config to add MCP server `renoise` with that URL, `transport: "streamable-http"`, `auth: "oauth"`, then have the user run `openclaw mcp login renoise` in their own terminal. |

Never start the MCP OAuth sign-in from your own shell (`codex mcp login`, `claude mcp`, `openclaw mcp login`, or a script): localhost callbacks tied to a subshell fail to deliver credentials to the host.

Verify by calling `get_account`. When it answers, generation is ready; the CLI below is optional.

## 2. Optional: the Native CLI

Needed only for the annotation board, the Claude Code Credits statusLine, or the user's own terminal/CI scripts. Skip otherwise; when needed, read `references/native-cli.md`.

## 3. Check Local Editing Readiness (Optional)

Detection only on macOS/Linux:

```bash
for tool in mmk ffmpeg ffprobe yt-dlp rn; do
  if command -v "$tool" >/dev/null 2>&1; then printf 'OK      %s
' "$tool"; else printf 'MISSING %s
' "$tool"; fi
done
```

Windows PowerShell:

```powershell
'mmk','ffmpeg','ffprobe','yt-dlp','rn' | ForEach-Object {
  if (Get-Command $_ -ErrorAction SilentlyContinue) { "OK      $_" } else { "MISSING $_" }
}
```

| Tool | Enables |
|------|---------|
| `mmk` (Multimedia Kit) | Primary local inspection, timeline editing, sound, and rendering |
| `ffmpeg` + `ffprobe` | Media conversion, mixing, inspection, and frame extraction |
| `yt-dlp` | Downloading linked source videos |
| `rn` (`renoise-kit`, optional) | Legacy gap helpers only (browser capture, OCR, delivery QA, remake scripts) |

Offer only relevant missing tools, and install only after confirmation:
- `mmk`: preinstalled in the Renoise sandbox; locally, install the Multimedia Kit SDK and add its `bin/` to `PATH`
- macOS/Homebrew: `brew install ffmpeg yt-dlp`
- Debian/Ubuntu: `sudo apt install ffmpeg`; current yt-dlp: `pipx install yt-dlp`
- Windows/winget: `winget install Gyan.FFmpeg yt-dlp.yt-dlp`
- Optional `rn` (only if needed): `uv tool install "renoise-kit[all]"`

Missing optional tools do not block generation or media analysis, which run through the Renoise MCP tools.

## 4. Report

Return a short readiness summary:

```text
Renoise tools (MCP): connected / action needed
Generation + media analysis: ready / action needed
Renoise CLI (board, statusLine, scripts): ready / not installed
Local editing & downloads (mmk, ffmpeg, yt-dlp; optional rn): ready / limited by ...
```

Apply host-specific extras only when that host exposes them (e.g. Claude Code's `/renoise:setup` statusLine wrapper).
