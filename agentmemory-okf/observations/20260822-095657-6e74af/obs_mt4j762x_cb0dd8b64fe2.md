---
type: Observation
title: Viewed hermes-workspace-context skill documentation
description: skill_view returned full skill details for hermes-workspace-context
resource: agentmemory://observation/obs_mt4j762x_cb0dd8b64fe2
tags: ["Hermes workspace management", "working directory / cwd", "git worktrees", "Hermes profiles", "Desktop app launch cwd", "observation"]
timestamp: 2026-08-22T15:26:49.731865+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

The skill_view tool was invoked for skill "hermes-workspace-context", returning its full documentation. The skill explains how Hermes determines working directories across CLI/TUI, Desktop app, messaging gateways, cron jobs, profiles, and git worktrees, including key rules about launch-time cwd behavior, session restarts, absolute paths, profile limitations, and HERMES_HOME on ZFS.

## Facts
- Skill name: hermes-workspace-context, version 1.0.0, author Hermes Agent, license MIT
- Manages Hermes project roots, working directories, Desktop cwd launch, profiles, and worktrees
- Tags: hermes, desktop, cwd, workspace, profiles, worktrees, configuration
- Related skills: hermes-agent, debugging-hermes-tui-commands
- Platforms: linux, macos, windows
- hermes desktop --cwd <path> is launch-time only and does not retarget an already-running Desktop session
- Profiles isolate config, memory, sessions, skills, cron jobs, and gateway state but do not restrict filesystem access
- Git worktrees are recommended over cwd-only isolation for parallel agents on the same repository
- HERMES_HOME on remote ZFS enables reliable remote WebUI sessions with local SQLite performance and snapshots

## Concepts
- Hermes workspace management
- working directory / cwd
- git worktrees
- Hermes profiles
- Desktop app launch cwd

## Files
- `hermes-workspace-context`

_Importance: 4 · Confidence: 1_
