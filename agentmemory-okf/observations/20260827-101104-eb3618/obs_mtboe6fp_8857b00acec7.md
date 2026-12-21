---
type: FileRead
title: Hermes Workspace Context skill documentation read
description: Read SKILL.md defining Hermes project roots, working directories, and launch behavior
resource: agentmemory://observation/obs_mtboe6fp_8857b00acec7
tags: ["Hermes workspace context", "working directory / project root", "Desktop cwd launch behavior", "Git worktrees", "HERMES_HOME", "fileread"]
timestamp: 2026-08-27T15:26:38.095902+00:00
source: agentmemory
session_id: 20260827_101104_eb3618
importance: 3
confidence: 1
---
# Summary

Read the Hermes Workspace Context skill documentation which defines how Hermes determines project roots and working directories across different interfaces (CLI/TUI, Desktop app, messaging gateways, cron jobs). The skill covers key rules about launch-time cwd behavior, session state persistence, absolute paths for config, profile vs workspace distinction, and git worktrees for parallel agent isolation.

## Facts
- Skill name: hermes-workspace-context, version 1.0.0, author Hermes Agent, license MIT
- Platforms: linux, macos, windows; tags include hermes, desktop, cwd, workspace, profiles, worktrees, configuration
- Working directory sources differ by interface: CLI/TUI uses launch directory, Desktop uses --cwd or HERMES_DESKTOP_CWD, gateways/cron use terminal.cwd in ~/.hermes/config.yaml or active profile
- Key rules: desktop --cwd is launch-time only, existing sessions keep old prompt state, use absolute paths for terminal.cwd, profiles are not sandboxes, worktrees better for parallel agent isolation
- HERMES_HOME on remote ZFS enables reliable remote sessions with SQLite performance and snapshots
- File path: /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md

## Concepts
- Hermes workspace context
- working directory / project root
- Desktop cwd launch behavior
- Git worktrees
- HERMES_HOME

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md`

_Importance: 3 · Confidence: 1_
