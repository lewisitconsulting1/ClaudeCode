# CLAUDE.md

## Project Overview

This is a **Claude Code infrastructure repository** that configures automated dependency management for Claude Code environments. It uses Claude Code's hook system to detect and install project dependencies across multiple programming languages when a web session starts.

## Repository Structure

```
.
├── CLAUDE.md                        # This file — project guidance for AI assistants
├── .claude/
│   ├── settings.json                # Claude Code hook configuration
│   └── hooks/
│       └── session-start.sh         # SessionStart hook script
└── .git/
```

This is a minimal, configuration-only repository with no application code, tests, or build system.

## How It Works

### SessionStart Hook

The core functionality lives in `.claude/hooks/session-start.sh`, which is registered via `.claude/settings.json` as a `SessionStart` hook. When a Claude Code session begins:

1. The hook checks for the `CLAUDE_CODE_REMOTE=true` environment variable — it **only runs in remote (web) Claude Code environments**, not locally.
2. It changes to `$CLAUDE_PROJECT_DIR` (the project root).
3. It detects and installs dependencies based on which manifest files exist:

| Detection File        | Package Manager | Command                                        |
|-----------------------|-----------------|------------------------------------------------|
| `package.json`        | npm             | `npm install`                                  |
| `requirements.txt`    | pip             | `pip install -r requirements.txt`              |
| `pyproject.toml`      | pip             | `pip install -e ".[dev]"` (falls back to `-e .`) |
| `go.mod`              | go              | `go mod download`                              |
| `Gemfile`             | bundler         | `bundle install`                               |
| `Cargo.toml`          | cargo           | `cargo fetch`                                  |

Python detection is mutually exclusive: `requirements.txt` takes priority over `pyproject.toml`.

## Conventions

### Shell Scripting

- Use `set -euo pipefail` (bash strict mode) in all scripts.
- Quote all variable expansions (`"$VAR"`).
- Use `${VAR:-}` for variables that may be unset to avoid unbound variable errors under `set -u`.
- Keep scripts idempotent — safe to re-run without side effects.
- Use conditional file existence checks (`[ -f "..." ]`) before running install commands.

### Hook Configuration

- Hooks are defined in `.claude/settings.json` under the `hooks` key.
- Hook commands reference scripts via `$CLAUDE_PROJECT_DIR` for portability.
- Scripts must be executable (`chmod +x`).

## Development Notes

- **No tests**: This is a configuration repository. Validate changes by reviewing script logic and testing in a Claude Code web session.
- **No CI/CD**: No automated pipelines. Changes are verified manually.
- **No linting**: No formal linter is configured. Follow the shell scripting conventions above.
- **Branch naming**: Feature branches follow the pattern `claude/<description>-<id>`.

## Adding Support for New Languages

To add dependency installation for a new language/ecosystem:

1. Edit `.claude/hooks/session-start.sh`.
2. Add a conditional block following the existing pattern:
   ```bash
   # Install <Language> dependencies if <manifest> exists
   if [ -f "<manifest-file>" ]; then
     <package-manager-install-command>
   fi
   ```
3. Place the new block after the existing language checks.
