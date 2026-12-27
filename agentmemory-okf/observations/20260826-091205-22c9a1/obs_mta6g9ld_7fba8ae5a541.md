---
type: CommandRun
title: File search for tq scripts returned no results
description: Searched home directory for tq_switch.sh and tq14/tq27 patterns
resource: agentmemory://observation/obs_mta6g9ld_7fba8ae5a541
tags: ["shell file search", "exit code handling", "commandrun"]
timestamp: 2026-08-26T14:16:36.235209+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 2
confidence: 1
---
# Summary

A terminal command searched the home directory for tq-related scripts (tq_switch.sh, *tq14*, *tq27*) but failed with exit code 255 and returned no results, indicating the target files were not present or the search could not complete.

## Facts
- Command: find ~ -name 'tq_switch.sh' -o -name '*tq14*' -o -name '*tq27*' 2>/dev/null | head -20
- Exit code: 255 (command failure)
- Output: empty (no matching files found)
- Error field: null

## Concepts
- shell file search
- exit code handling

## Files
- `~`

_Importance: 2 · Confidence: 1_
