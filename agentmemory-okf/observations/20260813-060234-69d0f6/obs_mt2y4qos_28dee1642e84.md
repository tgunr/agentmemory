---
type: file_write
title: Created AppleScript to purge HuggingFace notes from Recently Deleted
description: macOS Notes cleanup script for HuggingFace token notes
resource: agentmemory://observation/obs_mt2y4qos_28dee1642e84
tags: ["AppleScript", "macOS Notes app automation", "Recently Deleted folder", "file write", "file_write"]
timestamp: 2026-08-21T12:49:18.360891+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 5
confidence: 1
---
# Summary

An AppleScript cleanup script was created to permanently delete notes containing HuggingFace token names from the Notes app's Recently Deleted folder. It collects deleted note names and reports them in its return value. The script is written but not yet executed.

## Facts
- Wrote /tmp/purge_hf.applescript, resolved to /private/tmp/purge_hf.applescript, 390 bytes, verified.
- Script targets the Notes app "Recently Deleted" folder and iterates over every note.
- Deletes notes named exactly "HUGGINGFACE_TOKENS" or "HuggingFace", recording each name in a purged record.
- Returns a string starting with "PURGED: " followed by the purged contents.
- Lint was skipped because no linter exists for .applescript files.

## Concepts
- AppleScript
- macOS Notes app automation
- Recently Deleted folder
- file write

## Files
- `/tmp/purge_hf.applescript`
- `/private/tmp/purge_hf.applescript`

_Importance: 5 · Confidence: 1_
