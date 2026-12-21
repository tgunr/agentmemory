---
type: discovery
title: Hermes workspace context skill documentation viewed
description: Viewed hermes-workspace-context skill explaining project root and working directory resolution
resource: agentmemory://observation/obs_mtk39cem_5f9505fc8c4f
tags: ["Hermes workspace configuration", "terminal.cwd", "git worktrees", "HERMES_DESKTOP_CWD", "Hermes profiles", "discovery"]
timestamp: 2026-09-02T12:44:56.200272+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 1
---
# Summary

The user viewed the hermes-workspace-context skill, which documents how Hermes resolves the project working directory across CLI/TUI, Desktop app, messaging gateways, cron jobs, profiles, and git worktrees. It emphasizes that Desktop --cwd is launch-time only and requires a full quit/relaunch to retarget, while config changes need fresh sessions to be picked up. This matters for correctly switching projects and avoiding editing the wrong directory.

## Facts
- Skill name: hermes-workspace-context, version 1.0.0, author Hermes Agent, MIT license
- Tags: hermes, desktop, cwd, workspace, profiles, worktrees, configuration
- Related skills: hermes-agent, debugging-hermes-tui-commands
- CLI/TUI project root is the directory where hermes or hermes chat is run
- Desktop app initial directory is set via hermes desktop --cwd <path> or HERMES_DESKTOP_CWD env var; launch-time only
- Gateway and cron jobs use terminal.cwd in ~/.hermes/config.yaml or active profile equivalent
- Profiles isolate Hermes state/config/memory but do not restrict filesystem access
- Git worktrees are recommended for parallel agents editing the same repository
- HERMES_HOME on remote ZFS enables reliable sessions with SQLite performance and snapshots
- Config/profile changes require fresh session or process restart to take effect

## Concepts
- Hermes workspace configuration
- terminal.cwd
- git worktrees
- HERMES_DESKTOP_CWD
- Hermes profiles

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
