---
type: Error
title: Patch failed due to escape-drift detection
description: fix_cp857_names.py convert function reorder attempt
resource: agentmemory://observation/obs_mw8dyfbl_d1de4f13e130
tags: ["file patch / string replacement", "CP1254/CP857 encoding corruption recovery", "escape-drift detection", "Unicode replacement character U+FFFD", "error"]
timestamp: 2026-11-08T22:10:15.439071+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 4
confidence: 1
---
# Summary

A patch attempted to reorder validation logic in the convert() function within fix_cp857_names.py, placing the CP1254/CP857 corruption marker check before the encoding conversion block. The tool rejected the patch due to escape-drift between the provided old_string and actual file contents, specifically around backslash escaping in the replacement character check. No changes were applied; re-reading the file with correct escaping is required.

## Facts
- Patch tool invoked on /Users/davec/.hermes/cache/scratch/fix_cp857_names.py
- Operation returned success: false with escape-drift error
- Error indicates old_string backslash halving matches file but new_string correction could remove intentional backslashes
- Change would reorder checks in convert(): move corruption marker validation before cp1254/cp857 conversion block
- Function detects U+FFFD replacement character and attempts CP1254-to-CP857 decoding recovery

## Concepts
- file patch / string replacement
- CP1254/CP857 encoding corruption recovery
- escape-drift detection
- Unicode replacement character U+FFFD

## Files
- `/Users/davec/.hermes/cache/scratch/fix_cp857_names.py`

_Importance: 4 · Confidence: 1_
