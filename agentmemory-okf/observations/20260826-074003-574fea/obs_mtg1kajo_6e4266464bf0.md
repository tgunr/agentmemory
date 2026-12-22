---
type: CommandRun
title: Inspected hermes sessions rename CLI usage
description: Terminal command to check rename syntax and list recent sessions
resource: agentmemory://observation/obs_mtg1kajo_6e4266464bf0
tags: ["hermes sessions rename CLI", "command-line session management", "commandrun"]
timestamp: 2026-08-30T16:46:23.072713+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

Ran `hermes sessions rename --help` and `hermes sessions list` to discover the CLI syntax for renaming sessions and inspect recent sessions. The help output confirms rename takes a session_id and one or more title arguments. The target UI id 23b06d79 was not found in the current session list output.

## Facts
- Command: `hermes sessions rename [-h] session_id title [title ...]`
- Positional arguments: session_id (Session ID to rename), title (New title for the session, accepts multiple values)
- Option: -h, --help shows help message
- Grep for UI id 23b06d79 returned no matching session in the list
- Recent sessions include cron jobs (cron_4146a8cc1cca_*, cron_a9b330e497a5_*) and manual sessions like "Fix duplicate agentmemory" (ID 20260829_222045_99a6be)
- Exit code 0, no error

## Concepts
- hermes sessions rename CLI
- command-line session management

## Files
- `hermes`

_Importance: 4 · Confidence: 1_
