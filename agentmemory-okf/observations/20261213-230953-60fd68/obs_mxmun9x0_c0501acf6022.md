---
type: discovery
title: Discover hermes-workspace-context skill
description: Exploring Hermes project management and directory context rules
resource: agentmemory://observation/obs_mxmun9x0_c0501acf6022
tags: ["working directory context", "Hermes profiles", "Git worktrees", "project isolation", "hermes workspace context", "discovery"]
timestamp: 2026-12-14T05:45:57.492442+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the 'hermes-workspace-context' skill. This defines how Hermes determines its project root across different interfaces (Desktop, CLI, TUI) and provides guidelines for switching projects and managing isolation via profiles or git worktrees.

## Facts
- Hermes uses the working directory (CWD) as the project root for all filesystem, terminal, and editing tools.
- Desktop app CWD is set at launch via `hermes desktop --cwd <path>` or `HERMES_DESKTOP_CWD` env var; it cannot be changed in a running session.
- CLI/TUI context is determined by the directory where the `hermes` command is executed.
- Profiles provide isolated config/memory but do not restrict filesystem access.
- Git worktrees are recommended for parallel agents to avoid checkpoint/edit interference.
- `HERMES_HOME` can be used to redirect the config directory (e.g., to a ZFS volume).

## Concepts
- working directory context
- Hermes profiles
- Git worktrees
- project isolation
- hermes workspace context

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
