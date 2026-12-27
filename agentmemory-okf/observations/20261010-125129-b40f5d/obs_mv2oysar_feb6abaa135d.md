---
type: discovery
title: hermes-workspace-context skill documentation viewed
description: Viewed skill detailing Hermes workspace, cwd, profile, and worktree management
resource: agentmemory://observation/obs_mv2oysar_feb6abaa135d
tags: ["Hermes workspace configuration", "working directory management", "git worktrees", "Hermes profiles", "desktop cwd launch", "discovery"]
timestamp: 2026-10-10T17:52:08.635229+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

Viewed the hermes-workspace-context skill documentation which explains how Hermes determines the project root/working directory across CLI, Desktop, gateway, and cron interfaces. The skill covers key rules such as launch-time-only cwd behavior, the distinction between profiles and workspaces, worktree-based isolation for parallel agents, and using HERMES_HOME on ZFS for reliable remote sessions.

## Facts
- Skill name: hermes-workspace-context, version 1.0.0, author Hermes Agent, license MIT
- Platforms: linux, macos, windows; tags: hermes, desktop, cwd, workspace, profiles, worktrees, configuration
- Related skills: hermes-agent, debugging-hermes-tui-commands
- Working directory sources by interface: CLI/TUI launch dir, Desktop --cwd or HERMES_DESKTOP_CWD, terminal.cwd in ~/.hermes/config.yaml or active profile, git worktrees
- hermes desktop --cwd is launch-time only and does not retarget an already-running Desktop session
- Profiles isolate Hermes state/config/memory but do not restrict filesystem access
- Git worktrees recommended over cwd-only isolation for parallel agents editing the same repo
- HERMES_HOME on remote ZFS volume enables SQLite performance, snapshots/backups, and remote WebUI access

## Concepts
- Hermes workspace configuration
- working directory management
- git worktrees
- Hermes profiles
- desktop cwd launch

## Files
- `skill:hermes-workspace-context`

_Importance: 4 · Confidence: 1_
