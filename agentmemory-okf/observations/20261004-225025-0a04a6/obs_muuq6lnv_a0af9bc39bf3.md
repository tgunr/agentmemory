---
type: Error
title: Session search failed: message ID not found
description: Attempted to retrieve session messages with around_message_id 1 in session 20261002_015329_60e768
resource: agentmemory://observation/obs_muuq6lnv_a0af9bc39bf3
tags: ["session_search", "session message lookup", "message ID validation", "error"]
timestamp: 2026-10-05T04:04:03.494898+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 2
confidence: 0.9
---
# Summary

A session search was requested to look around message ID 1 in the specified session, but the session does not contain that message ID. The lookup failed, so no messages were returned.

## Facts
- Tool session_search returned success false with error: around_message_id 1 not in session_id 20261002_015329_60e768.
- Request parameters were around_message_id 1, detail adaptive, limit 3, sort newest, and window 3.

## Concepts
- session_search
- session message lookup
- message ID validation

_Importance: 2 · Confidence: 0.9_
