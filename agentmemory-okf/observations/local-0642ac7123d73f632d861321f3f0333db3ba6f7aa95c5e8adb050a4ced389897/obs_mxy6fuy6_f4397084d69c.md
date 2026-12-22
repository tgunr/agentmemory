---
type: CommandRun
title: SQLite email keyword filter query returned empty
description: Terminal command queried envidx.sqlite for yesterday's messages matching personal/legal keywords
resource: agentmemory://observation/obs_mxy6fuy6_f4397084d69c
tags: ["SQLite query", "email indexing", "keyword filtering", "Mac absolute time epoch conversion", "cron task", "commandrun"]
timestamp: 2026-12-22T04:01:34.830829+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 4
confidence: 1
---
# Summary

A post_tool_call observation recorded a terminal command that queried a local SQLite email index (envidx.sqlite) for messages received after December 21, 2026. The SQL joined messages with sender addresses and subjects, filtered subject lines against a list of personal, legal, and financial keywords, and returned zero results with a successful exit code. This appears to be a recurring cron task scanning for important incoming email.

## Facts
- Tool: terminal, duration 125 ms, status ok, exit code 0, no error
- Database path: /Users/davec/.hermes/cache/scratch/envidx.sqlite
- Query selected messages with date_received after 2026-12-21 00:00:00 UTC using Mac epoch offset 978307200
- Joined messages, subjects, and addresses tables; ordered by date_received desc; limited to 30 rows via head
- Keyword filter (case-insensitive): realtor, attorney, court, eviction, invoice, manager, boss, mom, dad, sister, brother, wife, family, carlton, deadline, due, urgent, action required, past due, interview, appointment
- Query output was empty; no matching messages found
- Associated task_id: cron:4146a8cc1cca:c9979828e46547079e747539d456ca59

## Concepts
- SQLite query
- email indexing
- keyword filtering
- Mac absolute time epoch conversion
- cron task

## Files
- `/Users/davec/.hermes/cache/scratch/envidx.sqlite`

_Importance: 4 · Confidence: 1_
