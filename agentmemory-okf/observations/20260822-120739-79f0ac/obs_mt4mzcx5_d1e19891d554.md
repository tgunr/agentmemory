---
type: discovery
title: Hermes Workspace Context Skill Documentation
description: Overview of Hermes project roots and directory management
resource: agentmemory://observation/obs_mt4mzcx5_d1e19891d554
tags: ["working directory", "git worktrees", "Hermes profiles", "cwd isolation", "HERMES_HOME", "discovery"]
timestamp: 2026-08-22T17:12:43.812494+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 5
confidence: 1
---
# Summary

The user retrieved the documentation for the 'hermes-workspace-context' skill. This provides critical knowledge on how Hermes determines its project root across different interfaces (Desktop, CLI, Gateway) and how to switch project contexts effectively.

## Facts
- Hermes uses the working directory (CWD) as the project root for filesystem tools, commands, and edits.
- Desktop app launch-time CWD is set via `hermes desktop --cwd <path>` or `HERMES_DESKTOP_CWD` env var.
- CLI/TUI project roots are determined by the directory where the `hermes` command is executed.
- Persistent directory configuration for gateways/cron is managed via `terminal.cwd` in `~/.hermes/config.yaml`.
- Profiles provide isolated state/config but do not restrict filesystem access.
- Git worktrees are recommended for parallel agents to prevent interference in the same repository.

## Concepts
- working directory
- git worktrees
- Hermes profiles
- cwd isolation
- HERMES_HOME

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
