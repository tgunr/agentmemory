---
type: CommandRun
title: hermes CLI session subcommand does not exist; correct is 'sessions'
description: Investigating hermes session management flags via terminal help output
resource: agentmemory://observation/obs_mtai1ppb_caaac1d39b3d
tags: ["hermes CLI session management", "CLI subcommand discovery", "commandrun"]
timestamp: 2026-08-26T19:41:12.669002+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 3
confidence: 1
---
# Summary

Ran hermes help to discover session management capabilities. The `session` subcommand does not exist; `sessions` (plural) is the valid command for managing session history including rename, export, prune, and delete. Session resumption is available via `--resume`/`-r` and `--continue`/`-c` flags.

## Facts
- `hermes session` is an invalid command choice; the correct subcommand is `hermes sessions`
- `sessions` manages session history: list, rename, export, prune, delete
- `--resume` / `-r SESSION` resumes a previous session by ID or title, or 'latest' for the most recent session
- `--continue` / `-c [SESSION_NAME]` continues a session
- `--no-restore-cwd` prevents cd into a resumed session's recorded working directory

## Concepts
- hermes CLI session management
- CLI subcommand discovery

## Files
- `hermes`

_Importance: 3 · Confidence: 1_
