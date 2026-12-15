---
type: discovery
title: Hermes Workspace Context Skill Discovery
description: Exploration of workspace management and directory context rules
resource: agentmemory://observation/obs_mxmwxaa1_9edfca81f4bf
tags: ["workspace management", "working directory (CWD)", "hermes profiles", "git worktrees", "hermes desktop launch behavior", "discovery"]
timestamp: 2026-12-14T06:49:43.753538+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 7
confidence: 1
---
# Summary

The user discovered the 'hermes-workspace-context' skill, which defines how Hermes manages project roots across different interfaces (CLI, Desktop, Gateways). This provides critical information on how to correctly switch projects and isolate agent environments using CWD, profiles, and git worktrees.

## Facts
- Hermes uses the working directory (CWD) as the project root for all filesystem and terminal tools.
- Desktop app CWD is set via `hermes desktop --cwd <path>` or `HERMES_DESKTOP_CWD` at launch time only.
- CLI/TUI context is determined by the directory where the `hermes` command is executed.
- Profiles provide isolated state/config but do not restrict filesystem access.
- Git worktrees are recommended for isolating multiple agents working on the same repository.
- Using `HERMES_HOME` on ZFS volumes is suggested for remote WebUI access and reliable sessions.

## Concepts
- workspace management
- working directory (CWD)
- hermes profiles
- git worktrees
- hermes desktop launch behavior

## Files
- `~/.hermes/config.yaml`

_Importance: 7 · Confidence: 1_
