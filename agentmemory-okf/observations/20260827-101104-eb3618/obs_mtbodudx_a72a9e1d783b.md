---
type: FileRead
title: Read hermes-workspace-context skill from spillover cache
description: Cached tool result containing the Hermes workspace/CWD management skill document
resource: agentmemory://observation/obs_mtbodudx_a72a9e1d783b
tags: ["Hermes workspace context", "working directory (cwd) resolution", "terminal.cwd config", "desktop --cwd launch flag", "HERMES_DESKTOP_CWD", "Hermes profiles", "git worktrees", "skill document caching / spillover cache", "fileread"]
timestamp: 2026-08-27T15:26:22.480090+00:00
source: agentmemory
session_id: 20260827_101104_eb3618
importance: 5
confidence: 1
---
# Summary

Read a spillover-cached tool result containing the full hermes-workspace-context skill, which documents how Hermes determines the working directory across CLI/TUI, Desktop, messaging gateways, cron jobs, profiles, and git worktrees. The key architectural takeaway is that `terminal.cwd` (or launch-time `--cwd`/`HERMES_DESKTOP_CWD`) governs the project root used by all filesystem, terminal, checkpoint, and edit tools, and that Desktop's `--cwd` cannot retarget an already-running session.

## Facts
- File read: /Users/davec/.hermes/cache/spillover/chatcmpl-tool-a571c43e0d0ab630.txt (offset 1, limit 2000; 44981 bytes; content truncated in response)
- Payload is JSON with success: true and skill name "hermes-workspace-context", version 1.0.0, author "Hermes Agent", license MIT, platforms linux/macos/windows
- Description: Manage Hermes project roots, working directories, Desktop cwd launch behavior, profiles, and worktrees
- Tags: hermes, desktop, cwd, workspace, profiles, worktrees, configuration; related_skills: hermes-agent, debugging-hermes-tui-commands
- Working directory = project root for filesystem tools, terminal commands, checkpoints, and code edits
- CLI/TUI CWD comes from where `hermes` or `hermes chat` is invoked
- Desktop app initial project directory comes from `hermes desktop --cwd <path>` or `HERMES_DESKTOP_CWD`
- Messaging gateways and cron jobs use `terminal.cwd` in `~/.hermes/config.yaml` (or equivalent in active profile)
- Profiles isolate Hermes state/config, but workspace is controlled separately by `terminal.cwd`
- Git worktrees are the recommended way to give parallel agents separate branches and working directories in one repo
- Key rule: `hermes desktop --cwd <path>` is launch-time only — it sets the initial project directory and does not change the CWD of an already-running Desktop app/session

## Concepts
- Hermes workspace context
- working directory (cwd) resolution
- terminal.cwd config
- desktop --cwd launch flag
- HERMES_DESKTOP_CWD
- Hermes profiles
- git worktrees
- skill document caching / spillover cache

## Files
- `/Users/davec/.hermes/cache/spillover/chatcmpl-tool-a571c43e0d0ab630.txt`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
