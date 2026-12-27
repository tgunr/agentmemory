---
type: Search
title: hermes-workspace-context skill documentation retrieved
description: skill_view for name: hermes-workspace-context
resource: agentmemory://observation/obs_muwdyuji_eb0d8d43088b
tags: ["hermes-workspace-context", "working directory project root", "Hermes Desktop cwd launch", "git worktrees isolation", "HERMES_HOME ZFS", "search"]
timestamp: 2026-10-06T07:57:38.714946+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

Retrieved the hermes-workspace-context skill documentation explaining how Hermes determines the project root across CLI/TUI, Desktop app, messaging gateways, cron jobs, profiles, and git worktrees. The document emphasizes that Desktop --cwd is launch-time only, profiles do not sandbox filesystem access, and worktrees are preferable for parallel agent isolation. This matters for correctly switching projects and avoiding editing the wrong directory.

## Facts
- Skill name: hermes-workspace-context, version 1.0.0, author Hermes Agent, license MIT
- Purpose: Manage Hermes project roots, working directories, Desktop cwd launch behavior, profiles, and worktrees
- Tags: hermes, desktop, cwd, workspace, profiles, worktrees, configuration
- Related skills: hermes-agent, debugging-hermes-tui-commands
- Desktop cwd is launch-time only via hermes desktop --cwd <path> or HERMES_DESKTOP_CWD; does not retarget an already-running Desktop session
- CLI/TUI uses the directory where hermes is run; gateway/cron uses terminal.cwd in ~/.hermes/config.yaml or active profile equivalent
- Profiles are not workspaces/sandboxes; they isolate config, memory, sessions, skills, cron, and gateway state but not filesystem access
- Git worktrees are recommended over cwd-only isolation for parallel agents editing the same repo
- HERMES_HOME on remote ZFS enables reliable sessions with local SQLite performance, snapshots/backups, and remote WebUI access

## Concepts
- hermes-workspace-context
- working directory project root
- Hermes Desktop cwd launch
- git worktrees isolation
- HERMES_HOME ZFS

_Importance: 5 · Confidence: 1_
