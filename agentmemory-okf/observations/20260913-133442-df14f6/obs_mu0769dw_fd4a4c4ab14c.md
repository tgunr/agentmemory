---
type: CommandRun
title: Query iMessage database for messages after March 14, 2026
description: Executing Python script to extract chat history from Apple's chat.db
resource: agentmemory://observation/obs_mu0769dw_fd4a4c4ab14c
tags: ["SQLite", "Apple Epoch timestamp", "macOS Messages database", "RCS", "SMS", "commandrun"]
timestamp: 2026-09-13T19:18:49.601321+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 5
confidence: 1
---
# Summary

The agent ran a Python script to parse the local SQLite messages database. It successfully calculated the Apple-specific epoch offset and retrieved message samples for specific handles to analyze recent communications.

## Facts
- Database path: /Users/davec/Library/Messages/chat.db
- Target handles: 1989 (RCS), 1996 (SMS), 1501 (Email)
- Apple timestamp format uses nanoseconds since 2001-01-01 00:00:00 UTC
- Handle 1989 contains 123 messages, including rent disputes and inquiries about chickens
- Handle 1996 contains 38 messages, including location sharing and mentions of a goat and mower

## Concepts
- SQLite
- Apple Epoch timestamp
- macOS Messages database
- RCS
- SMS

## Files
- `/Users/davec/Library/Messages/chat.db`

_Importance: 5 · Confidence: 1_
