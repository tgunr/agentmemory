---
type: CommandRun
title: SQLite email index query retrieves 40 recent messages
description: Terminal command queried envidx.sqlite for emails after 2026-12-20
resource: agentmemory://observation/obs_mxy6f2y8_9dfedd91ad0e
tags: ["SQLite database query", "email metadata indexing", "SQL JOIN across messages, subjects, addresses tables", "メールメタデータ検索", "日本語フィッシングメール", "commandrun"]
timestamp: 2026-12-22T04:00:58.544766+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 4
confidence: 1
---
# Summary

A terminal command ran a SQLite query against the Hermes email index database to retrieve the 40 most recent messages after a specific timestamp. The query joined messages with subjects and addresses tables, formatting dates from Unix epoch with a 978307200-second offset. Results show various emails including system cron jobs, agent messages, and newsletters, all dated 2057-12-21.

## Facts
- Command executed: sqlite3 query on envidx.sqlite at /Users/davec/.hermes/cache/scratch/
- Query selected ROWID, subject (truncated to 70 chars), sender address, and formatted date from messages joined with subjects and addresses
- Filter: messages with date_received after 2026-12-20 06:00:00 UTC (adjusted by -978307200 seconds offset)
- 40 results returned, ordered by date_received descending
- Output includes emails dated 2057-12-21 from senders including Hermes Agent, cron syncoid-runner jobs, LinkedIn, newsletters, and Japanese-language messages
- Command completed successfully in 140ms with no errors

## Concepts
- SQLite database query
- email metadata indexing
- SQL JOIN across messages, subjects, addresses tables
- メールメタデータ検索
- 日本語フィッシングメール

## Files
- `/Users/davec/.hermes/cache/scratch/envidx.sqlite`

_Importance: 4 · Confidence: 1_
