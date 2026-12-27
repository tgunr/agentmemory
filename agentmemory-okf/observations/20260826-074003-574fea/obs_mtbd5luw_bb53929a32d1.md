---
type: CommandRun
title: hermes sessions CLI help inspected
description: Ran `hermes sessions --help` and `hermes sessions rename --help` via terminal
resource: agentmemory://observation/obs_mtbd5luw_bb53929a32d1
tags: ["hermes sessions CLI", "SQLite session store management", "session rename command", "commandrun"]
timestamp: 2026-08-27T10:12:02.360250+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 3
confidence: 1
---
# Summary

Inspected the hermes sessions CLI to understand available subcommands and the rename syntax. The rename subcommand requires a session_id and a title, supporting multi-word titles via varargs. This establishes the interface for renaming sessions in the SQLite session store.

## Facts
- Command exit code was 0 with no error
- Available subcommands: list, export, delete, prune, archive, optimize, clean-markers, optimize-storage, repair, repair-routing, recover, stats, rename, pin, unpin, pinned, retitle-skills, browse, import
- `rename` usage: `hermes sessions rename [-h] session_id title [title ...]`
- `rename` takes a required `session_id` and one or more `title` positional arguments
- The sessions tool manages a SQLite session store

## Concepts
- hermes sessions CLI
- SQLite session store management
- session rename command

## Files
- `hermes sessions`

_Importance: 3 · Confidence: 1_
