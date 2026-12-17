---
type: CommandRun
title: Extract Apple Messages to Markdown
description: Python script to query chat.db and export message history
resource: agentmemory://observation/obs_mu076z85_dcd55077eddc
tags: ["SQLite query", "Apple absolute nanoseconds", "macOS chat.db", "Data extraction", "commandrun"]
timestamp: 2026-09-13T19:19:23.090465+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 5
confidence: 1
---
# Summary

A Python script was executed to query the macOS chat.db SQLite database. It extracted messages from specific handles since March 2026 and formatted them into a Markdown file for easier readability.

## Facts
- Database source: /Users/davec/Library/Messages/chat.db
- Date cutoff: March 14, 2026
- Target handles: 1989, 1996, 1501
- Export destination: /Users/davec/Downloads/james_west_messages.md
- Total messages exported: 161

## Concepts
- SQLite query
- Apple absolute nanoseconds
- macOS chat.db
- Data extraction

## Files
- `/Users/davec/Library/Messages/chat.db`
- `/Users/davec/Downloads/james_west_messages.md`

_Importance: 5 · Confidence: 1_
