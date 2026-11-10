# Install

## One command

macOS and Linux (Apple Silicon, Intel, x86_64 and arm64; the Linux binary is static and runs on any distribution):

```bash
curl -fsSL https://github.com/mikegorelikoff/unroad/releases/latest/download/install.sh | sh
```

Windows 10 and 11 (PowerShell):

```powershell
irm https://github.com/mikegorelikoff/unroad/releases/latest/download/install.ps1 | iex
```

## License key

The installer and these guides are open; the course itself (lessons, labs, quizzes) is proprietary and ships encrypted inside the engine. If you have a license key, pass it to the installer and the course is unlocked straight away:

```bash
curl -fsSL https://github.com/mikegorelikoff/unroad/releases/latest/download/install.sh | sh -s -- --license <your-key>
```

On Windows set `$env:UR_LICENSE = "<your-key>"` before the install command. Without a key you can still install; `/ur-start` asks your agent to collect it. The key is checked on your machine, offline.

## What the installer does

1. Detects your platform and downloads the release's `SHA256SUMS`.
2. Downloads the engine your agent uses (`ur`, one small binary) and the roadmap web app, and checks both against the checksums. Nothing is installed if a checksum does not match.
3. Puts the engine in `~/.local/bin` (Windows: `%LOCALAPPDATA%\unroad\bin`, added to your user PATH).
4. Puts the web app in `~/.unroad/web`.
5. Installs the six skills into every agent it finds: Claude Code (`~/.claude/skills`) and Codex (`~/.codex/skills`).
6. Adds a short, clearly marked unroad section to your agents' global instructions so every session knows how to work with unroad. See [How it works](How-it-works#the-managed-instructions-section).
7. Adds agent hooks: the agent is reminded where you are when a session starts, cannot edit your progress files directly, and is nudged to record a step once its checks pass. Claude Code and Codex are supported; Codex asks you to trust new hooks once in `/hooks`.
8. Unlocks the course if you passed a license key.
9. Checks for Node.js, which the web app needs.

No root, no Python, no package manager. Requirements: an agent that reads Agent Skills, git, and Node.js 20+ for the web app.

## Options

Pass options after `sh -s --`, for example `curl -fsSL https://github.com/mikegorelikoff/unroad/releases/latest/download/install.sh | sh -s -- --agent all`:

| Option | Does |
|---|---|
| `--version <tag>` | install a specific release (default: latest) |
| `--agent claude\|codex\|all` | which agents get the skills (default: every agent found) |
| `--target <dir>` | install the skills into this folder, for example a project's `.agents/skills` |
| `--bin <dir>` | where to put the engine (default: `~/.local/bin`) |
| `--no-web` | skip the web app |
| `--no-skills` | install only the engine |
| `--license <key>` | unlock the course with your license key |
| `--no-agents-md` | leave your agents' global instructions untouched |
| `--no-hooks` | do not add agent hooks |
| `--uninstall` | remove the engine, the web app, the skills and the managed section; keep your progress |
| `--purge` | with `--uninstall`, also delete `~/.unroad` |

On Windows use environment variables instead: `UR_VERSION`, `UR_INSTALL_DIR`, `UR_AGENT`, `UR_NO_WEB=1`, `UR_NO_AGENTS_MD=1`, `UR_NO_HOOKS=1`, `UR_LICENSE`.

## Update

Run the install command again. Your progress in `~/.unroad` and your lab files are kept.

## Uninstall

```bash
curl -fsSL https://github.com/mikegorelikoff/unroad/releases/latest/download/install.sh | sh -s -- --uninstall
```

Add `--purge` to delete your progress too.
