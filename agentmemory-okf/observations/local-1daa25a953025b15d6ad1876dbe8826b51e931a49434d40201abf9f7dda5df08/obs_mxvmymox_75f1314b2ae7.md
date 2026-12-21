---
type: CommandRun
title: Checked nightly.log for indexer stats and timeout errors
description: Cron job task df2ba22a5941 ran tail/grep on nightly.log
resource: agentmemory://observation/obs_mxvmymox_75f1314b2ae7
tags: ["nightly log monitoring", "indexer statistics", "socket timeout", "idempotent skip", "basic-memory summary notes", "commandrun"]
timestamp: 2026-12-20T09:20:45.921267+00:00
source: agentmemory
session_id: local-1daa25a953025b15d6ad1876dbe8826b51e931a49434d40201abf9f7dda5df08
importance: 3
confidence: 1
---
# Summary

A terminal check of nightly.log revealed a TimeoutError with exit=1 in one process, while the indexer summary showed a successful run with 0 failures. The indexer processed 41 of 1496 items, writing 255 new notes and skipping 9998 as idempotent.

## Facts
- Tail of nightly.log showed a TimeoutError on sock.recv_into with exit=1 from one process
- Indexer JSON summary: indexed 41, skipped 1455, failed 0, total 1496
- Session totals: 10693 total sessions, 10253 distillable
- Summary write stats: written 255, skipped (idempotent) 9998, no-content 0
- Notes directory is /home/davec/.startup/basic-memory/summary/agentmemory

## Concepts
- nightly log monitoring
- indexer statistics
- socket timeout
- idempotent skip
- basic-memory summary notes

## Files
- `/home/davec/data/okf/nightly.log`
- `/home/davec/.startup/basic-memory/summary/agentmemory`

_Importance: 3 · Confidence: 1_
