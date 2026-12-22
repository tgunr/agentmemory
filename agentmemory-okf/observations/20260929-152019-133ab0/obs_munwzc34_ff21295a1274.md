---
type: CommandRun
title: Git commit fixes kanban worker spawn launcher fallback
description: Commit 965e649eab in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_munwzc34_ff21295a1274
tags: ["git commit", "hermes launcher", "ModuleNotFoundError", "kanban worker spawn", "sys.path insert", "commandrun"]
timestamp: 2026-09-30T09:39:58.574553+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 6
confidence: 1
---
# Summary

A git commit was made fixing kanban worker spawns by falling back to the installation-bound hermes launcher when spawning child processes. The change ensures _module_hermes_argv() and _resolve_hermes_bin use runtime_command(install_root) rather than bare python -m hermes_cli.main, preventing ModuleNotFoundError caused by missing sys.path inserts in child environments.

## Facts
- Committed changes to hermes_cli/kanban_db_dispatch.py and gateway/run.py (61 insertions, 4 deletions)
- Commit hash: 965e649eab; previous: 09e6f93390
- _module_hermes_argv() now returns runtime_command(install_root) via .hermes/bin/hermes launcher instead of bare "python -m hermes_cli.main" to avoid ModuleNotFoundError in child processes
- gateway/run.py _resolve_hermes_bin mirrors the launcher guard for update/restart argv
- Working tree still has 4 modified and 1 untracked file in apps/desktop and package.json
- Command was flagged by security scan (HIGH) but auto-approved by smart approval; exit code 0

## Concepts
- git commit
- hermes launcher
- ModuleNotFoundError
- kanban worker spawn
- sys.path insert

## Files
- `hermes_cli/kanban_db_dispatch.py`
- `gateway/run.py`

_Importance: 6 · Confidence: 1_
