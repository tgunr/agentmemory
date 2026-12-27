---
type: CommandRun
title: himalaya envelope list executed via terminal
description: Listed 25 email envelopes from the default account using himalaya CLI
resource: agentmemory://observation/obs_my2aa2zx_62a6465e1f41
tags: ["himalaya CLI", "email envelope listing", "cron syncoid-runner ZFS replication", "commandrun"]
timestamp: 2026-12-25T01:00:08.493212+00:00
source: agentmemory
session_id: local-dd7fb751b04129ed8456a7bd33ffff5db1b80b22fb9a96abfd8c14d6aa924f1e
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list email envelopes from the default account with a page size of 25. The command completed successfully in 955 ms and returned a formatted table of recent emails, including automated cron ZFS replication reports and various newsletter and shopping notifications. No errors occurred; the output was piped through head -60.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 2&>1 | head -60
- Tool: terminal, status: ok, duration: 955 ms, no error
- Output is a table with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample envelope IDs include 370201 down to 370185 (output truncated)
- Messages include cron syncoid-runner ZFS replication reports from davec@carltontc.com
- Other senders include Houston Chronicle, ROCKLER, Etsy Sellers, Apple, Uber, Polymaker, Kickstarter Pledges, PlantSnap
- Account used: default

## Concepts
- himalaya CLI
- email envelope listing
- cron syncoid-runner ZFS replication

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
