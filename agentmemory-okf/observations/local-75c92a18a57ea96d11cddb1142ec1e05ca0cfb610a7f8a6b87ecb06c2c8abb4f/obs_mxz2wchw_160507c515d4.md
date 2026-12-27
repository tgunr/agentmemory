---
type: CommandRun
title: Queried Hermes state.db for recent system prompt tool groups
description: Ran python3 sqlite3 script against ~/.hermes/state.db to inspect last 3 system_prompts rows
resource: agentmemory://observation/obs_mxz2wchw_160507c515d4
tags: ["SQLite database introspection", "system prompt tool groups", "Hermes state management", "commandrun"]
timestamp: 2026-12-22T19:10:11.780292+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Hermes system_prompts database to reveal which tool groups are configured in recent prompts. Two JSON prompts contained tool_search descriptions listing groups such as agentmemory, docmost, personal_assistant, and whiteboard, while the third prompt was non-JSON. The command was auto-approved under a pre-existing user preference for heredoc execution.

## Facts
- Command connected to ~/.hermes/state.db and selected rowid, hash, prompt from system_prompts ordered by rowid desc limit 3
- Rowid 1670 (hash 19efafb5afa5): 81138 chars, JSON, tool groups: agentmemory, desktop_ui, docmost, personal_assistant, reminders_kanban, whiteboard
- Rowid 1669 (hash ca0faaaec52f): 86748 chars, JSON, tool groups: agentmemory, desktop_ui, docmost, ollama-router, personal_assistant, redmine, reminders_kanban, whiteboard, zen
- Rowid 1668 (hash cbeeb34dcde3): 31671 chars, non-JSON content
- Extraction used regex (\S+) tools \(\d+\) on tool_search function descriptions
- Command exit code 0, duration 416ms; flagged for heredoc script execution and auto-approved via saved 'always' approval

## Concepts
- SQLite database introspection
- system prompt tool groups
- Hermes state management

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
