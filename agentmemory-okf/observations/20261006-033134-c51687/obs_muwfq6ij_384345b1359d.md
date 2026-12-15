---
type: discovery
title: Hermes Workspace Context Skill Discovery
description: Documentation for managing Hermes project roots and working directories
resource: agentmemory://observation/obs_muwfq6ij_384345b1359d
tags: ["working directory (CWD)", "Git worktrees", "Hermes profiles", "project root", "HERMES_HOME", "discovery"]
timestamp: 2026-10-06T08:46:53.556236+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 7
confidence: 1
---
# Summary

The agent retrieved the 'hermes-workspace-context' skill documentation. This provides essential rules for how Hermes determines its project root across different interfaces (Desktop, CLI, Gateway) and how to manage workspace isolation using profiles and Git worktrees.

## Facts
- Hermes uses the working directory (CWD) as the project root for all filesystem and terminal operations.
- Desktop app CWD is set at launch via `hermes desktop --cwd <path>` or `HERMES_DESKTOP_CWD` environment variable; it cannot be changed in an active session.
- CLI/TUI usage depends on the directory where the `hermes` command is executed.
- Persistent CWD for gateways and cron jobs is managed via `terminal.cwd` in `~/.hermes/config.yaml`.
- Git worktrees are recommended for isolating parallel agents working on the same repository.
- Profiles provide isolated configuration and state but do not provide filesystem sandboxing.
- `HERMES_HOME` can be used to point to a ZFS volume for improved performance and snapshots.

## Concepts
- working directory (CWD)
- Git worktrees
- Hermes profiles
- project root
- HERMES_HOME

## Files
- `~/.hermes/config.yaml`

_Importance: 7 · Confidence: 1_
