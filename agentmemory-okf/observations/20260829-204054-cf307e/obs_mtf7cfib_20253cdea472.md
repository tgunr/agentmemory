---
type: Observation
title: Loaded hermes-workspace-context skill for Hermes project/cwd setup
description: Skill guidance on Hermes working directories, Desktop launch cwd, profiles, and worktrees.
resource: agentmemory://observation/obs_mtf7cfib_20253cdea472
tags: ["Hermes workspace context", "working directory project root", "Desktop --cwd launch behavior", "HERMES_DESKTOP_CWD", "terminal.cwd configuration", "Hermes profiles", "git worktrees", "HERMES_HOME ZFS", "observation"]
timestamp: 2026-08-30T02:40:27.772275+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-workspace-context skill, which explains that Hermes treats the working directory as the project root and that Desktop --cwd only sets the initial launch cwd. It warns that existing sessions may retain old prompt state and recommends absolute config paths, fresh restarts, profiles only for state isolation, and git worktrees for parallel agents. This is important for preventing edits in the wrong directory and isolating multi-agent work.

## Facts
- Hermes uses the working directory as the project root for filesystem tools, terminal commands, checkpoints, and code edits; the source of that directory depends on the interface.
- CLI/TUI uses the directory where hermes or hermes chat is launched; Desktop initial project directory is set by hermes desktop --cwd with an absolute path or by HERMES_DESKTOP_CWD; gateways and cron jobs use terminal.cwd in ~/.hermes/config.yaml or the active profile.
- hermes desktop --cwd is launch-time only and does not change the CWD of an already-running Desktop app or session; quit the Desktop process fully and relaunch, and start a fresh session or restart Hermes after config, profile, or launch cwd changes because existing sessions may keep old prompt state.
- Use absolute paths for durable config, preferring /Users/davec/AI/agentmemory over . for terminal.cwd; set it with hermes config set terminal.cwd /Users/davec/AI/agentmemory and then restart Hermes, gateway, or Desktop.
- Profiles are not workspaces or sandboxes: they provide isolated config, memory, sessions, skills, cron jobs, and gateway state, but do not restrict filesystem access; workspace control remains separate via terminal.cwd.
- Git worktrees are safer than cwd-only isolation for parallel agents editing the same repository so branches, changes, and checkpoint histories do not interfere.
- Moving ~/.hermes to a remote ZFS volume with HERMES_HOME or reinstall gives local SQLite filesystem performance, snapshots and backups, and allows remote WebUI access.

## Concepts
- Hermes workspace context
- working directory project root
- Desktop --cwd launch behavior
- HERMES_DESKTOP_CWD
- terminal.cwd configuration
- Hermes profiles
- git worktrees
- HERMES_HOME ZFS

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
