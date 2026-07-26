# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

This repository currently contains only a devcontainer setup (`.devcontainer/devcontainer.json`) — no application code exists yet. The project name ("docker-volume-maker") implies a tool for creating/managing Docker volumes, but the implementation, language, and structure haven't been decided. When adding the first code, pick a stack deliberately and update this file with real build/lint/test commands and architecture notes — don't leave this section stale.

## Communication Style
- Don't patronize
- Skip the praise
- No small talk
- Be direct and concise
- Assume I can handle technical detail

## Workflow
- Before answering, ask what you need to know to answer well and point out any assumptions you would otherwise make.
- Start with the smallest change that can solve the task.
- If in doubt about possible choices, do not assume anything, but always ask what to do.
- Before making any code changes, explain your planned approach first.
- Always use the semver pattern for releases.

## Git guidelines
- All major changes go into a new (standard) git branch (no Claude worktree nonsense).
- Always document ALL changes and update ALL docs before a commit.
- Never commit changes without showing me the diff first and getting confirmation.
- Always put unrelated changes into separate commits.

## Performance and safety
- Prefer correctness and clarity first, then optimize based on evidence.
- Avoid unnecessary allocations, copies, and string cloning in hot paths.
- Keep unsafe code out unless absolutely necessary; if used, document the invariants clearly.
- Preserve deterministic behavior where practical.

## What to avoid
- Large refactors unrelated to the task.
- Renaming files, modules, or public items without a clear need.
- Introducing new abstractions before they are justified by repeated patterns.
- Mixing formatting-only changes with behavioral changes unless requested.


## Development environment

Development happens inside the devcontainer defined in `.devcontainer/devcontainer.json`:
- Base image: `mcr.microsoft.com/devcontainers/base:ubuntu-24.04`, with Docker-in-Docker (Compose v2) and the GitHub CLI (`gh`) installed as features.
- `hadolint` is installed for Dockerfile linting — run it against any Dockerfile you add (`hadolint <path>`).
- Claude Code auth persists across container rebuilds via a mounted volume (`claude-config-${devcontainerId}` → `/home/vscode/.claude`).
- The VS Code Docker/Containers extensions and YAML schema for `compose.y*ml` / `docker-compose*.y*ml` are pre-configured — keep Compose files matching those globs so schema validation keeps working.
