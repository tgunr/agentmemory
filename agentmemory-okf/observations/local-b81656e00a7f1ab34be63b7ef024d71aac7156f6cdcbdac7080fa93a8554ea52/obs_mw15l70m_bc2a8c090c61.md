---
type: FileRead
title: Read turns_total and replies_since methods in warden/store.py
description: Grep of warden/store.py reveals turn-counting query methods
resource: agentmemory://observation/obs_mw15l70m_bc2a8c090c61
tags: ["SQLite queries", "reply rate limiting", "store layer methods", "Telegram bot persistence", "fileread"]
timestamp: 2026-11-03T20:41:37.986730+00:00
source: agentmemory
session_id: local-b81656e00a7f1ab34be63b7ef024d71aac7156f6cdcbdac7080fa93a8554ea52
importance: 3
confidence: 1
---
# Summary

Inspected the store layer to understand how outbound reply counts are measured, including a time-windowed count gated on action='sent'. This informs rate-limiting or reply-quota logic in the warden agent.

## Facts
- turns_total(contact_id) counts rows in turns table where role='out' for the contact
- replies_since(contact_id, since_ts) counts rows where role='out', ts >= since_ts, and action='sent'
- stats() aggregates SUM(role='in'), SUM(role='out') from turns and counts contacts
- Queries use self.db.execute with parameterized SQLite placeholders
- File is /Users/davec/Desktop/telegram-warden/warden/store.py

## Concepts
- SQLite queries
- reply rate limiting
- store layer methods
- Telegram bot persistence

## Files
- `/Users/davec/Desktop/telegram-warden/warden/store.py`

_Importance: 3 · Confidence: 1_
