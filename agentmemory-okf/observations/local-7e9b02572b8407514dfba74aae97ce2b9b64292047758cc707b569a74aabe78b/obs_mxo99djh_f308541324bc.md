---
type: CommandRun
title: Query Mail SQLite Envelope Index
description: Executing Node.js script to analyze message counts in Mail database
resource: agentmemory://observation/obs_mxo99djh_f308541324bc
tags: ["SQLite", "Envelope Index", "macOS Mail database", "node:sqlite", "commandrun"]
timestamp: 2026-12-15T05:22:49.421670+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 4
confidence: 1
---
# Summary

A Node.js script was executed via terminal to query the macOS Mail Envelope Index SQLite database. The script calculated message counts for specific time ranges to debug/analyze message availability.

## Facts
- Database path: /Users/davec/Library/Mail/V10/MailData/Envelope Index
- Query 1: Messages received after 2026-12-03T10:55:00Z (count: 58431, min: 1058230086, max: 1797306423)
- Query 2: Messages received between 2026-12-03 and current time (count: 0)
- Used node:sqlite DatabaseSync API

## Concepts
- SQLite
- Envelope Index
- macOS Mail database
- node:sqlite

## Files
- `/Users/davec/Library/Mail/V10/MailData/Envelope Index`
- `/tmp/q1.txt`

_Importance: 4 · Confidence: 1_
