---
type: CommandRun
title: Nightly log tail shows indexer and session processing stats
description: Terminal command executed successfully on Dec 26 2026
resource: agentmemory://observation/obs_my47qzxi_bdfd8343874b
tags: ["nightly log processing", "indexer statistics", "idempotent document writing", "terminal command execution", "commandrun"]
timestamp: 2026-12-26T09:24:51.174745+00:00
source: agentmemory
session_id: local-d69821565ca3b798fb752d01832f58651c492a3f6c53d0cfff569ed6a7725333
importance: 3
confidence: 1
---
# Summary

A terminal command successfully tailed the nightly processing log, showing indexer results (10 indexed, 1497 skipped out of 1507), session counts (11110 total), and document write stats (89 written, 10838 idempotent skips). The command also confirmed the log file metadata and system timestamp. This indicates a routine nightly data processing job completed without errors.

## Facts
- Command: tail -n 15 /home/davec/data/okf/nightly.log; echo "---"; ls -l /home/davec/data/okf/nightly.log; date
- Exit code: 0, status: ok, no error
- Indexer stats: indexed=10, skipped=1497, failed=0, total=1507
- Sessions: 11110 total (23 pages), distillable: 10927
- Written: 89 documents, skipped idempotent: 10838, no-content: 0
- Log file size: 20130 bytes, owner davec:davec, modified Dec 26 03:24
- Notes dir: /home/davec/.startup/basic-memory/summary/agentmemory

## Concepts
- nightly log processing
- indexer statistics
- idempotent document writing
- terminal command execution

## Files
- `/home/davec/data/okf/nightly.log`

_Importance: 3 · Confidence: 1_
