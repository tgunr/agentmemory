---
type: FileRead
title: Loaded hermes-workspace-context skill documentation
description: Skill covering Hermes project roots, cwd launch behavior, profiles, and worktrees
resource: agentmemory://observation/obs_mvwzhvk7_1fb71f24dbcf
tags: ["Hermes workspace context", "terminal.cwd configuration", "Desktop cwd launch behavior", "HERMES_DESKTOP_CWD", "HERMES_HOME", "git worktrees", "Hermes profiles isolation", "project root resolution", "fileread"]
timestamp: 2026-10-31T22:40:00.768190+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 4
confidence: 1
---
# Summary

The agent loaded the hermes-workspace-context skill, which documents how Hermes determines its project root across CLI/TUI, Desktop, gateways/cron, profiles, and worktrees. Key takeaways: `--cwd`/`HERMES_DESKTOP_CWD` are launch-time only, `terminal.cwd` in config governs persistent/gateway contexts, profiles are not sandboxes, and git worktrees are the preferred isolation method for parallel agents. This matters for correctly answering project-switching questions and avoiding wrong-directory edits.

## Facts
- Skill name: hermes-workspace-context, version 1.0.0, author Hermes Agent, MIT license, platforms linux/macos/windows
- Related skills: hermes-agent, debugging-hermes-tui-commands
- Hermes uses the working directory as project root for filesystem tools, terminal commands, checkpoints, and code edits
- CLI/TUI cwd = directory where `hermes` or `hermes chat` is run
- Desktop app cwd comes from launch flag `hermes desktop --cwd <path>` or env var `HERMES_DESKTOP_CWD`
- Messaging gateways and cron jobs use `terminal.cwd` in `~/.hermes/config.yaml` or the active profile equivalent
- `hermes desktop --cwd <path>` is launch-time only and does not change CWD of an already-running Desktop session
- After changing config, profile, or launch cwd, start a fresh session or restart the Hermes process
- Prefer absolute paths (e.g. /Users/davec/AI/agentmemory) over `.` for durable `terminal.cwd` config
- Profiles give separate config, memory, sessions, skills, cron jobs, and gateway state but do NOT restrict filesystem access (not sandboxes)
- Git worktrees are recommended over cwd-only isolation for parallel agents on the same repo
- Set cwd persistently with `hermes config set terminal.cwd /Users/davec/AI/agentmemory` then restart Hermes/gateway/desktop
- HERMES_HOME on a remote ZFS volume enables reliable sessions: local filesystem performance for SQLite, snapshots/backups, and remote WebUI access

## Concepts
- Hermes workspace context
- terminal.cwd configuration
- Desktop cwd launch behavior
- HERMES_DESKTOP_CWD
- HERMES_HOME
- git worktrees
- Hermes profiles isolation
- project root resolution
- skill documentation

_Importance: 4 · Confidence: 1_
