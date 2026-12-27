---
type: CommandRun
title: Inspected nightly.log exit codes and recent run output
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_my47r1l8_f24bf7c46faf
tags: ["log inspection", "nightly batch processing", "indexer", "exit codes", "idempotent processing", "commandrun"]
timestamp: 2026-12-26T09:24:53.324124+00:00
source: agentmemory
session_id: local-d69821565ca3b798fb752d01832f58651c492a3f6c53d0cfff569ed6a7725333
importance: 3
confidence: 1
---
# Summary

A terminal command inspected /home/davec/data/okf/nightly.log, displaying recent exit codes and the tail of the latest nightly run. The log indicates an indexer processed 1503 items (1 indexed, 1502 skipped idempotently, 0 failed) and expected source directories were missing, but the run itself exited cleanly.

## Facts
- Command: grep -n "exit=" /home/davec/data/okf/nightly.log | tail -5; echo "---"; tail -n 40 /home/davec/data/okf/nightly.log | head -30
- Last 5 exit codes: line 335 exit=1, line 358 exit=0, line 405 exit=1, line 428 exit=0, line 451 exit=0
- Log shows indexer started detached (pid 3660041) with indexed=1, skipped=1502, failed=0, total=1503
- Total sessions: 11049 (23 pages), distillable: 10838; written: 0, skipped idempotent: 10838
- Source dirs not found: /tmp/chatgpt-export/User Online Activity, /home/davec/data/okf/raw/chatgpt
- Command completed with exit_code 0, status ok, no error

## Concepts
- log inspection
- nightly batch processing
- indexer
- exit codes
- idempotent processing

## Files
- `/home/davec/data/okf/nightly.log`

_Importance: 3 · Confidence: 1_
