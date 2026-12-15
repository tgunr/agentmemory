---
type: discovery
title: Hermes Workspace Context Skill Discovery
description: Documentation for managing Hermes project roots and working directories
resource: agentmemory://observation/obs_mxmwmmtu_e11612ce264b
tags: ["workspace management", "working directory (CWD)", "git worktrees", "Hermes profiles", "environment isolation", "discovery"]
timestamp: 2026-12-14T06:41:26.802034+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 7
confidence: 1
---
# Summary

The agent retrieved the 'hermes-workspace-context' skill documentation. This provides critical instructions on how Hermes determines its working directory across different interfaces (Desktop, CLI, TUI) and how to isolate agent environments using profiles or git worktrees.

## Facts
- Hermes uses the working directory (CWD) as the project root for filesystem tools, terminal commands, and code edits.
- Desktop app CWD is set via `hermes desktop --cwd <path>` or `HERMES_DESKTOP_CWD` at launch only.
- Profiles provide isolated state (config, memory, sessions) but do not restrict filesystem access.
- Git worktrees are recommended for isolating multiple agents working on the same repository.
- Configurable CWD for messaging gateways/cron is managed via `terminal.cwd` in `~/.hermes/config.yaml`.
- Using `HERMES_HOME` on ZFS volumes can improve reliability and enable remote WebUI access.

## Concepts
- workspace management
- working directory (CWD)
- git worktrees
- Hermes profiles
- environment isolation

## Files
- `~/.hermes/config.yaml`

_Importance: 7 · Confidence: 1_
