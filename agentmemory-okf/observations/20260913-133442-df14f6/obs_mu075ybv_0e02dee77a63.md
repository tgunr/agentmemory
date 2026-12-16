---
type: CommandRun
title: Query iMessage chat database
description: Analyzing message counts and timestamps for specific handle IDs
resource: agentmemory://observation/obs_mu075ybv_0e02dee77a63
tags: ["SQLite", "iMessage database schema", "Apple Cocoa Core Data timestamps", "commandrun"]
timestamp: 2026-09-13T19:18:35.272742+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 4
confidence: 1
---
# Summary

The terminal command executed a SQL query against the local iMessage database to aggregate message statistics. This identifies the volume and temporal range of communication for specific contact IDs.

## Facts
- Database located at ~/Library/Messages/chat.db
- Handle 1989 has 286 messages (Earliest: 795215045706372992, Latest: 811003888496235904)
- Handle 1996 has 84 messages (Earliest: 795790617570998016, Latest: 809011713332080000)
- Handle 1501 returned no results for the query

## Concepts
- SQLite
- iMessage database schema
- Apple Cocoa Core Data timestamps

## Files
- `~/Library/Messages/chat.db`

_Importance: 4 · Confidence: 1_
