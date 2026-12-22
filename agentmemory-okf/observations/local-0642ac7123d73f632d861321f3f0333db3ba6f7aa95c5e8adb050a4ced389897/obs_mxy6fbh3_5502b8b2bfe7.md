---
type: CommandRun
title: SQLite query on email index database
description: Terminal command queried envidx.sqlite for sender message statistics
resource: agentmemory://observation/obs_mxy6fbh3_5502b8b2bfe7
tags: ["SQLite database query", "email message analysis", "envidx", "commandrun"]
timestamp: 2026-12-22T04:01:09.591458+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 5
confidence: 1
---
# Summary

A terminal command executed a SQLite query against envidx.sqlite to analyze email message senders, counts, and recent subjects. The query joins messages with subjects and addresses, filters by a date threshold, groups by sender, and orders by most recent message. This appears to be part of an email indexing or analysis workflow.

## Facts
- Tool: terminal, duration: 619ms, status: ok, no error
- Database path: /Users/davec/.hermes/cache/scratch/envidx.sqlite
- SQL queried messages, subjects, and addresses tables grouped by sender address
- Filter: date_received after strftime('%s','2026-12-18 00:00:00','utc')-978307200
- Output columns: sender address, message count, truncated subject (first 60 chars)
- Top sender: davec@mac.com with 5526 messages
- Task ID: cron:4146a8cc1cca:c9979828e46547079e747539d456ca59
- Output truncated after displaying ~50 sender rows

## Concepts
- SQLite database query
- email message analysis
- envidx

## Files
- `/Users/davec/.hermes/cache/scratch/envidx.sqlite`

_Importance: 5 · Confidence: 1_
