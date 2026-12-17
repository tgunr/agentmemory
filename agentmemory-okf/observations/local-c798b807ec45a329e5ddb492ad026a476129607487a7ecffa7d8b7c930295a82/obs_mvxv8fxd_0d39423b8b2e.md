---
type: CommandRun
title: Discover hermes sessions CLI commands
description: Exploring session management utilities in hermes
resource: agentmemory://observation/obs_mvxv8fxd_0d39423b8b2e
tags: ["SQLite session management", "CLI tool discovery", "database maintenance", "hermes sessions", "commandrun"]
timestamp: 2026-11-01T13:28:28.317052+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 3
confidence: 1
---
# Summary

The user executed 'hermes sessions --help' to understand the capabilities of the session management CLI. This reveals a robust set of maintenance and recovery tools for managing SQLite session data within the hermes ecosystem.

## Facts
- The 'hermes sessions' command manages a SQLite-based session store.
- Available subcommands include list, export, prune, archive, optimize, repair, and recover.
- Maintenance commands exist for repairing schema (repair), optimizing storage (optimize-storage), and managing prompts (repair-prompts, refresh-prompts).
- The tool supports database operations like set-journal-mode and vacuuming via optimize.

## Concepts
- SQLite session management
- CLI tool discovery
- database maintenance
- hermes sessions

_Importance: 3 · Confidence: 1_
