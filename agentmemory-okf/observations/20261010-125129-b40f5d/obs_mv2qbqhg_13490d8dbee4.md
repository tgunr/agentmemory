---
type: FileRead
title: Read hermes-workspace-context skill documentation
description: SKILL.md for hermes-workspace-context (v1.0.0)
resource: agentmemory://observation/obs_mv2qbqhg_13490d8dbee4
tags: ["Hermes workspace context", "working directory / project root", "Desktop cwd launch behavior", "HERMES_DESKTOP_CWD", "terminal.cwd config", "profiles vs workspaces", "git worktrees for parallel agents", "fileread"]
timestamp: 2026-10-10T18:30:12.426905+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the SKILL.md for hermes-workspace-context, which documents how Hermes determines the project root/working directory across interfaces (CLI/TUI, Desktop, gateways/cron, profiles, worktrees). It includes key rules (launch-time-only --cwd, absolute paths, profiles aren't sandboxes) and per-interface switching instructions. The output was truncated during the Profiles section.

## Facts
- Skill covers Hermes project roots, working directories, Desktop cwd launch behavior, profiles, and worktrees
- CLI/TUI project root is the directory where `hermes` or `hermes chat` is run
- Desktop app initial project directory comes from `hermes desktop --cwd <path>` or `HERMES_DESKTOP_CWD` env var at launch
- Messaging gateways and cron jobs use `terminal.cwd` in `~/.hermes/config.yaml` or active profile
- Profiles provide isolated config/memory/sessions/skills but do not restrict filesystem access; workspace still controlled by `terminal.cwd`
- `hermes desktop --cwd` is launch-time only and does not retarget an already-running Desktop app/session
- Use absolute paths for durable config (e.g., `/Users/davec/AI/agentmemory`)
- Git worktrees recommended over cwd-only isolation for parallel agents on same repo
- Changing config/profile/launch cwd requires starting a fresh session or restarting Hermes process
- Desktop already running: quit fully then relaunch with desired `--cwd`
- Gateway/cron config: `hermes config set terminal.cwd <path>` then restart
- Profile creation: `hermes profile create <name>` then set `terminal.cwd`
- Content was truncated mid-way through Profiles section

## Concepts
- Hermes workspace context
- working directory / project root
- Desktop cwd launch behavior
- HERMES_DESKTOP_CWD
- terminal.cwd config
- profiles vs workspaces
- git worktrees for parallel agents

## Files
- `SKILL.md`

_Importance: 4 · Confidence: 1_
