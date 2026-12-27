---
type: CommandRun
title: SQLite query against Hermes state database for project-related messages
description: Ran python3 heredoc querying /home/davec/.hermes/state.db
resource: agentmemory://observation/obs_mxykwwqd_a6a985ab8b65
tags: ["SQLite database query", "Hermes state database", "terminal command execution", "プロジェクト状態検査", "commandrun"]
timestamp: 2026-12-22T10:46:44.917187+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

A terminal command queried the Hermes state database to inspect recent messages referencing /Users/davec/projects. The output revealed a YouTube playlist download task (t_e558747b), a Develop kanban board, and directory listings, all used to understand recent session context. The command executed successfully with exit code 0.

## Facts
- Tool: terminal, command ran python3 against sqlite3 state.db at /home/davec/.hermes/state.db
- Query: messages where content like '%/Users/davec/projects%' and timestamp > 1797933000, ordered by timestamp desc limit 10
- Duration: 2184 ms, exit code 0, no error
- Results included task t_e558747b "Download YouTube music playlist to /Volumes/alpha/media/newmusic", status ready, workspace dir @ /Users/davec/projects/Develop
- Results included kanban board path /Users/davec/.hermes/kanban/boards/develop/kanban.db
- Command was flagged as script execution via heredoc and auto-approved by an 'always' approval saved earlier

## Concepts
- SQLite database query
- Hermes state database
- terminal command execution
- プロジェクト状態検査

## Files
- `/home/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
