---
type: Observation
title: Hermes workspace context skill viewed
description: skill_view for hermes-workspace-context
resource: agentmemory://observation/obs_mv2nxg8r_a6537cf1fe1e
tags: ["Hermes working directory / project root", "hermes desktop --cwd", "terminal.cwd config", "Hermes profiles", "git worktrees", "HERMES_HOME", "Hermes workspace context", "contexto del espacio de trabajo Hermes", "observation"]
timestamp: 2026-10-10T17:23:06.742858+00:00
source: agentmemory
session_id: 20261010_113107_103528
importance: 3
confidence: 1
---
# Summary

Viewed the hermes-workspace-context skill documentation explaining how Hermes determines project roots across CLI, Desktop, gateway/cron, profiles, and worktrees. The skill covers launch-time cwd behavior, config persistence, profile isolation limits, and recommendations for parallel agent work using git worktrees and HERMES_HOME on ZFS.

## Facts
- Skill name: hermes-workspace-context, version 1.0.0, author Hermes Agent, license MIT
- Tags: hermes, desktop, cwd, workspace, profiles, worktrees, configuration
- Related skills: hermes-agent, debugging-hermes-tui-commands
- Platforms: linux, macos, windows
- CLI/TUI project root is the directory where hermes or hermes chat is run
- Desktop app initial project directory set via hermes desktop --cwd <path> or HERMES_DESKTOP_CWD; launch-time only, does not retarget running sessions
- Gateway/cron working directory set via terminal.cwd in ~/.hermes/config.yaml or active profile
- Profiles isolate Hermes state/config/memory but do not restrict filesystem access
- Git worktrees recommended for parallel agent isolation on same repository
- HERMES_HOME on remote ZFS enables SQLite performance, snapshots/backups, and remote WebUI access
- Absolute paths preferred for durable terminal.cwd config

## Concepts
- Hermes working directory / project root
- hermes desktop --cwd
- terminal.cwd config
- Hermes profiles
- git worktrees
- HERMES_HOME
- Hermes workspace context
- contexto del espacio de trabajo Hermes

## Files
- `skill:hermes-workspace-context`

_Importance: 3 · Confidence: 1_
