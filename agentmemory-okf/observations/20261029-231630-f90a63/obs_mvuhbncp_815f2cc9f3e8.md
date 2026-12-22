---
type: Observation
title: Viewed hermes-workspace-context skill documentation
description: Skill view for managing Hermes project roots, working directories, Desktop cwd, profiles, and worktrees
resource: agentmemory://observation/obs_mvuhbncp_815f2cc9f3e8
tags: ["Hermes workspace context", "working directory as project root", "terminal.cwd configuration", "Hermes profiles", "git worktrees", "HERMES_DESKTOP_CWD", "HERMES_HOME", "observation"]
timestamp: 2026-10-30T04:35:44.752482+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 4
confidence: 1
---
# Summary

The hermes-workspace-context skill was viewed to understand how Hermes determines project roots across interfaces. The documentation explains that the working directory is the project root, with different sources for CLI/TUI, Desktop app, gateways/cron, profiles, and git worktrees. Key operational rules include launch-time-only Desktop cwd, absolute paths for durable config, restart requirements after changes, and worktrees for parallel agent isolation.

## Facts
- Skill name: hermes-workspace-context, version 1.0.0, author: Hermes Agent, license: MIT
- Platforms: linux, macos, windows; tags: hermes, desktop, cwd, workspace, profiles, worktrees, configuration
- Working directory serves as project root for filesystem tools, terminal commands, checkpoints, and code edits
- CLI/TUI uses launch directory; Desktop uses hermes desktop --cwd path or HERMES_DESKTOP_CWD (launch-time only)
- Gateways/cron use terminal.cwd in ~/.hermes/config.yaml or active profile equivalent
- Profiles isolate Hermes state/config/memory but do not restrict filesystem access
- Git worktrees recommended for parallel agents editing same repository to avoid checkpoint interference
- HERMES_HOME on remote ZFS enables SQLite performance, snapshots/backups, remote WebUI access
- Use absolute paths for terminal.cwd; config/profile changes require session restart to take effect

## Concepts
- Hermes workspace context
- working directory as project root
- terminal.cwd configuration
- Hermes profiles
- git worktrees
- HERMES_DESKTOP_CWD
- HERMES_HOME

_Importance: 4 · Confidence: 1_
