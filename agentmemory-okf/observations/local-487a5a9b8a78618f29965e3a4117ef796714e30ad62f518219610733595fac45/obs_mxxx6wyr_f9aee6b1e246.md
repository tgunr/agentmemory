---
type: CommandRun
title: List Hermes sessions via terminal
description: Ran hermes sessions list --limit 15 with tail to view recent sessions
resource: agentmemory://observation/obs_mxxx6wyr_f9aee6b1e246
tags: ["Hermes CLI", "session management", "terminal command", "commandrun"]
timestamp: 2026-12-21T23:42:40.995627+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to list Hermes sessions, limited to 15 results piped through tail. The command completed successfully with exit code 0, displaying a table of recent sessions including titles, workspaces, last active timestamps, and session IDs. This provides visibility into recent conversation history across multiple workspaces.

## Facts
- Command: hermes sessions list --limit 15 2&>1 | tail -30
- Exit code: 0, duration: 4016ms, status: ok
- Task ID: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
- Most recent session: /session-librarian (workspace: davec, just now)
- Sessions span workspaces davec, Hermes, Desktop with IDs starting with local-
- One session has ID 0f99e600123d without local- prefix

## Concepts
- Hermes CLI
- session management
- terminal command

_Importance: 3 · Confidence: 1_
