---
type: CommandRun
title: hermes CLI session subcommand help exploration
description: Ran hermes session --help and hermes --help to inspect session management options
resource: agentmemory://observation/obs_mtbd5g2h_65b7581385cc
tags: ["CLI subcommand discovery", "hermes sessions", "session resume and continue flags", "commandrun"]
timestamp: 2026-08-27T10:11:54.899864+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 3
confidence: 1
---
# Summary

Explored the hermes CLI to find session management commands. The `session` subcommand does not exist; sessions are managed via the `sessions` subcommand and `--resume`/`--continue` flags. This matters for correctly invoking session rename/export/list operations in future automation.

## Facts
- `hermes session` is invalid; error lists valid subcommands
- The correct subcommand is `hermes sessions` (plural): Manage session history (list, rename, export, prune, delete)
- `--resume SESSION` / `-r SESSION` resumes a previous session by ID or title, or passes 'latest' for the most recent session
- `--continue SESSION_NAME` / `-c [SESSION_NAME]` continues a session
- `--no-restore-cwd` prevents cd into a resumed session's recorded working directory

## Concepts
- CLI subcommand discovery
- hermes sessions
- session resume and continue flags

## Files
- `hermes CLI binary`

_Importance: 3 · Confidence: 1_
