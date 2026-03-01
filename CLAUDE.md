# CLAUDE.md

## Project Overview

This is a Claude Code configuration repository. It provides a reusable SessionStart hook that automatically installs project dependencies when running in remote Claude Code environments (Claude Code on the web).

## Repository Structure

```
.
├── CLAUDE.md                          # This file — guidance for AI assistants
├── .claude/
│   ├── settings.json                  # Claude Code hook configuration
│   └── hooks/
│       └── session-start.sh           # Auto-dependency installer script
└── .git/
```

## Key Components

### SessionStart Hook (`.claude/hooks/session-start.sh`)

A bash script that runs automatically when a Claude Code web session begins. It:

- Only executes when `CLAUDE_CODE_REMOTE=true` (remote/web environments)
- Detects package manager manifest files and installs dependencies accordingly
- Supports: Node.js (`npm`), Python (`pip`), Go (`go mod`), Ruby (`bundler`), Rust (`cargo`)

### Hook Configuration (`.claude/settings.json`)

Registers the session-start hook via the `SessionStart` event so it runs at the beginning of every remote session.

## Development Guidelines

### Adding New Language Support

To support a new language/package manager, add a new block in `session-start.sh` following the existing pattern:

```bash
if [ -f "<manifest-file>" ]; then
  <install-command>
fi
```

### Script Conventions

- Scripts use `set -euo pipefail` for strict error handling
- Guard clauses check for the remote environment before proceeding
- All work is done relative to `$CLAUDE_PROJECT_DIR`

### Git Workflow

- The default branch is `master`
- Feature branches use the `claude/` prefix
- Commit messages should be clear and descriptive

## Environment Variables

| Variable | Purpose |
|---|---|
| `CLAUDE_CODE_REMOTE` | Set to `"true"` in remote/web Claude Code sessions |
| `CLAUDE_PROJECT_DIR` | Root directory of the current project |
