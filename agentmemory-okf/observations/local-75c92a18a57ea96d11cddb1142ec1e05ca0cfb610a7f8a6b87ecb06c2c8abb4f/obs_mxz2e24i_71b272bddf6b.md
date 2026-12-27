---
type: CommandRun
title: Inspected latest Hermes system prompt in SQLite database
description: Read the most recent system_prompts row from ~/.hermes/state.db using Python sqlite3
resource: agentmemory://observation/obs_mxz2e24i_71b272bddf6b
tags: ["SQLite database inspection", "Python sqlite3", "system_prompts table", "JSON serialization", "Hermes agent state", "commandrun"]
timestamp: 2026-12-22T18:55:58.530512+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 3
confidence: 1
---
# Summary

A diagnostic command inspected the latest system prompt stored in the Hermes state database. It confirmed the prompt is a large JSON-serialized string with a small set of top-level keys. This helps establish how the active system prompt is persisted and formatted.

## Facts
- Command ran in ~/.hermes and queried system_prompts ordered by rowid descending, limit 1.
- The prompt value is a string with length 86748 characters.
- The string parses as valid JSON and has top-level keys: version, tools, delegation_backend.
- The command exited with code 0 and no error message.
- Tool output noted the command was auto-approved because script execution via heredoc matched a previously saved always approval.

## Concepts
- SQLite database inspection
- Python sqlite3
- system_prompts table
- JSON serialization
- Hermes agent state

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
