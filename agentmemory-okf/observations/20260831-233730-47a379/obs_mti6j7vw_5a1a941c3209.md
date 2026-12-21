---
type: discovery
title: Session consolidation scripts directory not found
description: Expected index_okf_to_am.py missing from ~/.hermes/skills/session-consolidation/scripts/
resource: agentmemory://observation/obs_mti6j7vw_5a1a941c3209
tags: ["session consolidation scripts", "file system path verification", "discovery"]
timestamp: 2026-09-01T04:41:03.400841+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list and inspect the session-consolidation scripts directory and read index_okf_to_am.py, but both the directory and file are missing at /Users/davec/.hermes/skills/session-consolidation/scripts/. This indicates the expected skill script is not installed or the path is incorrect.

## Facts
- Directory /Users/davec/.hermes/skills/session-consolidation/scripts/ does not exist
- File index_okf_to_am.py not found at expected path
- Command exit code was 0 despite file-not-found errors from ls, head, and wc

## Concepts
- session consolidation scripts
- file system path verification

## Files
- `/Users/davec/.hermes/skills/session-consolidation/scripts/index_okf_to_am.py`
- `/Users/davec/.hermes/skills/session-consolidation/scripts/`

_Importance: 3 · Confidence: 1_
