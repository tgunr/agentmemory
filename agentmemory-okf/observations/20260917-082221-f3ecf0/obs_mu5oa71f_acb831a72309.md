---
type: CommandRun
title: iMessage content analysis via SQLite query
description: Queried chat.db for message text vs attributedBody across four handles
resource: agentmemory://observation/obs_mu5oa71f_acb831a72309
tags: ["SQLite database", "Apple Messages chat.db", "attributedBody", "Apple epoch timestamp", "iMessage content analysis", "commandrun"]
timestamp: 2026-09-17T15:16:37.535313+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

A Python script queried the local iMessage SQLite database to analyze content presence across four specific handles after March 14, 2026. The results show nearly all messages (376 of 377) contain attributedBody data, while only 167 have readable text, and one message lacks both content types. This indicates attributedBody is the dominant content carrier, likely for rich media or formatted messages.

## Facts
- Database path: /Users/davec/Library/Messages/chat.db
- Filtered by handle ROWIDs: 1989, 1996, 1501, 1388
- Date cutoff: 2026-03-14 using Apple epoch (offset 978307200 seconds)
- Total rows returned: 377
- Messages with text: 167
- Messages with attributedBody: 376
- Messages with neither text nor attributedBody: 1

## Concepts
- SQLite database
- Apple Messages chat.db
- attributedBody
- Apple epoch timestamp
- iMessage content analysis

## Files
- `/Users/davec/Library/Messages/chat.db`

_Importance: 4 · Confidence: 1_
