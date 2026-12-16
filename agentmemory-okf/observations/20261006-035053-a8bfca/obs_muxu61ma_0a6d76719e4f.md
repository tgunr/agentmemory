---
type: discovery
title: Inspect Kilo Code Task Storage
description: Listing recent task directories and their contents in global storage
resource: agentmemory://observation/obs_muxu61ma_0a6d76719e4f
tags: ["task storage", "JSON metadata", "conversation history", "discovery"]
timestamp: 2026-10-07T08:18:54.512250+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 3
confidence: 1
---
# Summary

The agent explored the local filesystem to identify the structure and contents of recent Kilo Code task data. This helps locate conversation histories, metadata, and UI messages for context retrieval.

## Facts
- Task storage location: ~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/tasks
- Task directories are named with UUIDs
- Typical task files include: api_conversation_history.json, ui_messages.json, task_metadata.json, and checkpoints
- Most recent task: 019d498c-a781-7137-8e0c-bb2bc573b574 (modified 2026-04-01)

## Concepts
- task storage
- JSON metadata
- conversation history

## Files
- `~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/tasks`

_Importance: 3 · Confidence: 1_
