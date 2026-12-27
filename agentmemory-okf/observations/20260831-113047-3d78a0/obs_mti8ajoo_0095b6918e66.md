---
type: CommandRun
title: Fetch all conversations failed at 175/448
description: python3 /tmp/abacus-export/fetch_all.py
resource: agentmemory://observation/obs_mti8ajoo_0095b6918e66
tags: ["conversation export", "batch fetch", "non-zero exit", "commandrun"]
timestamp: 2026-09-01T05:30:18.017009+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

The export script successfully fetched the first 175 conversations without skips or failures, then terminated with exit code 255. The remaining 273 conversations were not fetched, so the export is incomplete and the cause of termination needs investigation.

## Facts
- Total conversations to fetch: 448
- Progress reached 175/448 with ok=175, skipped=0, fail=0
- Command exited with code 255
- No explicit error message was returned beyond the progress output

## Concepts
- conversation export
- batch fetch
- non-zero exit

## Files
- `/tmp/abacus-export/fetch_all.py`

_Importance: 5 · Confidence: 1_
