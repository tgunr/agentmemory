---
type: FileRead
title: Hermes Workspace Context skill document read
description: Read SKILL.md explaining Hermes working directory, profiles, worktrees, and CWD launch behavior
resource: agentmemory://observation/obs_mupwjf06_7fd1cb4ec0f6
tags: ["Hermes workspace context", "terminal.cwd configuration", "HERMES_DESKTOP_CWD", "Git worktrees", "Hermes profiles", "fileread"]
timestamp: 2026-10-01T19:03:08.208651+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

Read the Hermes Workspace Context skill document at /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md. The document explains how Hermes determines the project root across CLI/TUI, Desktop, gateways/cron, profiles, and git worktrees, plus rules for switching projects and launching Desktop into a specific directory. This matters for understanding why Hermes may edit the wrong directory and how to isolate parallel agents.

## Facts
- Hermes uses the working directory as the project root for filesystem tools, terminal commands, checkpoints, and code edits
- CLI/TUI project root is the directory where hermes or hermes chat is run; Desktop app uses hermes desktop --cwd <path> or HERMES_DESKTOP_CWD at launch time only
- Messaging gateways and cron jobs use terminal.cwd in ~/.hermes/config.yaml or the active profile value
- hermes desktop --cwd is launch-time only and does not change the CWD of an already-running Desktop session
- Profiles provide isolated Hermes config/memory/sessions but do not restrict filesystem access; workspace is controlled separately by terminal.cwd
- Git worktrees are recommended over cwd-only isolation for parallel agents editing the same repository
- HERMES_HOME on remote ZFS enables reliable sessions with SQLite performance, snapshots/backups, and remote WebUI access
- Durable config should use absolute paths; changing config/profile/launch cwd requires a fresh session or restart to take effect

## Concepts
- Hermes workspace context
- terminal.cwd configuration
- HERMES_DESKTOP_CWD
- Git worktrees
- Hermes profiles

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md`

_Importance: 4 · Confidence: 1_
