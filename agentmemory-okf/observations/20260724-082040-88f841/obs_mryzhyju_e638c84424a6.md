---
type: discovery
title: Hermes Workspace Context Skill Discovery
description: Understanding Hermes project roots and directory management
resource: agentmemory://observation/obs_mryzhyju_e638c84424a6
tags: ["workspace management", "working directory (cwd)", "git worktrees", "hermes profiles", "HERMES_HOME", "discovery"]
timestamp: 2026-07-24T13:36:47.647947+00:00
source: agentmemory
session_id: 20260724_082040_88f841
importance: 7
confidence: 1
---
# Summary

The agent discovered the `hermes-workspace-context` skill, which details how Hermes manages project roots across different interfaces (Desktop, CLI, Gateway). This information is critical for correctly navigating the filesystem and isolating agent environments using worktrees or profiles.

## Facts
- Hermes uses the working directory (CWD) as the project root for filesystem tools and code edits.
- Desktop app CWD is set at launch via `hermes desktop --cwd <path>` or `HERMES_DESKTOP_CWD` env var.
- CLI/TUI uses the directory from which the `hermes` command is executed.
- Persistent CWD for gateways/cron jobs is managed via `terminal.cwd` in `~/.hermes/config.yaml` or active profiles.
- Git worktrees are recommended for isolating parallel agents working on the same repository.
- Profiles isolate configuration and memory but do not restrict filesystem access.
- Using `HERMES_HOME` on ZFS is recommended for remote WebUI access and reliable sessions.

## Concepts
- workspace management
- working directory (cwd)
- git worktrees
- hermes profiles
- HERMES_HOME

## Files
- `~/.hermes/config.yaml`

_Importance: 7 · Confidence: 1_
