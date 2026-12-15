---
type: CommandRun
title: System Discovery: Scripts and Process Status
description: Checking Hermes scripts, data directory, and AM REST worker status
resource: agentmemory://observation/obs_mwdc49jz_abe8eca44d35
tags: ["process monitoring", "automation scripts", "AM REST worker", "okf data consolidation", "commandrun"]
timestamp: 2026-11-12T09:17:39.546487+00:00
source: agentmemory
session_id: local-ba992732cdc02e66dd9096062973ddcec7b55fa19cebb58a6b6853ccbe00c0e4
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic command to inspect the environment. The inspection reveals a collection of conversion and synchronization scripts in the Hermes directory and confirms that the expected AM REST worker process is currently inactive on port 3111.

## Facts
- /Users/davec/.hermes/scripts/ contains numerous Python automation scripts (e.g., abacus_to_okf.py, claude_to_okf.py, okf_to_agentmemory.py).
- /Users/davec/data/consolidated-okf/ contains a 'bundle' directory and an 'indexed.js' file.
- The 'AM REST worker' (dist/index.mjs) is NOT running as per pgrep check.
- No process is listening on TCP port 3111.

## Concepts
- process monitoring
- automation scripts
- AM REST worker
- okf data consolidation

## Files
- `/Users/davec/.hermes/scripts/`
- `/Users/davec/data/consolidated-okf/`

_Importance: 3 · Confidence: 1_
