---
type: CommandRun
title: Scan observation files for compression failures
description: Ran python3 /tmp/scan_failures.py via terminal hook
resource: agentmemory://observation/obs_mwur8rxr_df6aa80635df
tags: ["memory compression engine", "observation scanning", "compression failure analysis", "commandrun"]
timestamp: 2026-11-24T13:53:09.231239+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

A terminal command executed /tmp/scan_failures.py to scan 10019 observation files comprising 55578 observations. The scan identified 441 failed compressions and 7 pending compressions, totaling 448 remaining compression issues. The command ran successfully with no errors in 3987ms.

## Facts
- Scanned 10019 observation files containing 55578 total observations
- Found 441 failed compressions and 7 pending compressions (448 total remaining)
- Command completed successfully with exit code 0 in 3987ms
- Script executed: /tmp/scan_failures.py

## Concepts
- memory compression engine
- observation scanning
- compression failure analysis

## Files
- `/tmp/scan_failures.py`

_Importance: 5 · Confidence: 1_
