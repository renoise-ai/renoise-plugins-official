# Optional Native Renoise CLI

The native Go CLI is needed only for the annotation board, the Claude Code Credits statusLine, or the user's own terminal/CI scripts. Conversations never generate through it.

## Detect, Install, or Update

Detect without changing the host:

| Host | Detection |
|---|---|
| macOS / Linux shell | `command -v node; command -v renoise; uname -s; uname -m` |
| Windows PowerShell | `Get-Command node, renoise -ErrorAction SilentlyContinue; [System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture` |

Node.js is required by the installer and local helpers; Bun is optional.

If `renoise` exists, verify the plugin contract rather than trusting a static version number:

```text
renoise version
renoise help task create
renoise help task cost
renoise help task wait
renoise help analyze
renoise help auth exec
renoise help auth login
```

Outputs must contain the exact usage paths `renoise task create`, `renoise task cost`, `renoise task wait`, `renoise analyze`, and `renoise auth exec`; flags `--prompt-file` (create), `--edit` (cost), `--mode` (analyze), and `--web` (auth login). Older builds may show parent help and still exit 0.

`--ensure` keeps the **managed** CLI current from `https://download.renoise.ai/cli/latest.json` (installs/replaces only the managed target when missing, incompatible, or outdated, without editing shell profiles):

```text
node "<PLUGIN_ROOT>/skills/renoise-setup/scripts/install-cli.mjs" --ensure
```

| Host | Managed target |
|---|---|
| macOS / Linux | `~/.local/bin/renoise` |
| Windows | `%LOCALAPPDATA%\Renoise\bin\renoise.exe` |

After `--ensure`, prefer that managed binary for the session (`export PATH="$HOME/.local/bin:$PATH"` on Unix, or prepend `%LOCALAPPDATA%\Renoise\bin` on Windows).

For a dry run (no downloads):

```text
node "<PLUGIN_ROOT>/skills/renoise-setup/scripts/install-cli.mjs" --check
```

The installer supports macOS, Windows, and Linux on x64 or ARM64 (`.tar.gz` on Unix, `.zip` on Windows) and verifies `checksums.txt`. Show installed vs latest version, archive, whether an existing file will be replaced, and target path. For **manual** `--install`, **ask for explicit confirmation** first, then run:

```text
node "<PLUGIN_ROOT>/skills/renoise-setup/scripts/install-cli.mjs" --install
```

If the managed directory is absent from `PATH` or another `renoise` binary wins `PATH`, explain the platform-specific change and ask separately before editing shell profiles or Windows user environment (restart Desktop apps after a `PATH` change).

For manual downloads, read `https://download.renoise.ai/cli/latest.json`, verify SHA-256 against `checksums.txt` in its version directory before extracting, and confirm before writing files. Re-verify the five command contracts after installation; if any is missing, stop and ask the user to upgrade rather than recreating commands.

## Authenticate the CLI

First run `renoise auth status --json`. If not authenticated, the Agent—not the user—runs:

```bash
renoise auth login --web --json
```

Keep the command running while it opens the authorization page. The user only signs in and clicks **Allow and connect** in the browser; never ask them to open a terminal, copy an API key, or paste a secret into chat. The CLI receives the credential via a one-time localhost callback and saves it with restricted permissions, then setup continues automatically. (`RENOISE_API_KEY` remains the override for CI and containers.)

Verify:

```bash
renoise account status --json
renoise model --json
```

If browser auth fails, rerun `renoise auth login --web --json`. Direct the user to account settings only on an explicit account/permission error; never fall back to pasting secrets in chat.
