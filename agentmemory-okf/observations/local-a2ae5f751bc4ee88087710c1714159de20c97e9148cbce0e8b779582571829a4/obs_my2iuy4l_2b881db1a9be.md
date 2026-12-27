---
type: CommandRun
title: Himalaya email envelope list returned no rows for two dates and accounts
description: Terminal command via cron task to list emails on 2026-12-23 and 2026-12-24
resource: agentmemory://observation/obs_my2iuy4l_2b881db1a9be
tags: ["himalaya CLI", "email envelope listing", "awk field parsing", "cron task automation", "commandrun"]
timestamp: 2026-12-25T05:00:18.885830+00:00
source: agentmemory
session_id: local-a2ae5f751bc4ee88087710c1714159de20c97e9148cbce0e8b779582571829a4
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to enumerate email envelopes via the himalaya CLI for both default and gmail accounts across two dates. The command completed successfully but returned no envelope rows, suggesting either no mail on those dates or a parsing/filtering issue with the awk delimiter.

## Facts
- Tool: terminal, executed under cron task id cron:4146a8cc1cca:b2262efc331548f8bc661c01bce68a9e
- Command looped over dates 2026-12-23 and 2026-12-24 for himalaya accounts default and gmail
- Used /opt/homebrew/bin/himalaya envelope list --account <account> date <date> --page-size 40 piped to awk -F'┆' 'NF>3 {print $2, $4, $5, $6}'
- Output contained only section headers (== default 2026-12-23 ==, == gmail 2026-12-23 ==, etc.) with no envelope data rows
- Exit code 0, no error, duration 389 ms

## Concepts
- himalaya CLI
- email envelope listing
- awk field parsing
- cron task automation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
