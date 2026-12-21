---
type: file_write
title: Wrote AppleScript to delete duplicate HuggingFace token Notes
description: Creates /tmp/delete_hf2.applescript that removes Notes named HUGGINGFACE_TOKENS or HuggingFace
resource: agentmemory://observation/obs_mt2y1wcl_5a5f7d4fc3a4
tags: ["AppleScript", "macOS Notes automation", "token storage cleanup", "HuggingFace API token", "script-based deletion with exclusion list", "file_write"]
timestamp: 2026-08-21T12:47:05.730006+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 4
confidence: 1
---
# Summary

A macOS AppleScript was authored to clean up possibly duplicate token-bearing Notes in the Notes app, deleting only notes named "HUGGINGFACE_TOKENS" or "HuggingFace" while sparing "HuggingFace Token". The script reports a DELETED_COUNT value for verification, indicating a cleanup step tied to managing a HuggingFace API token stored in Notes. It appears to be a second iteration (hf2) of the deletion script.

## Facts
- Script written to /tmp/delete_hf2.applescript (resolved to /private/tmp/delete_hf2.applescript), 428 bytes, verified
- Targets note names: "HUGGINGFACE_TOKENS" and "HuggingFace"
- Explicitly preserves any note named "HuggingFace Token" (exclusion condition)
- Uses `tell application "Notes"` to iterate `every note`, collect matches into `toDelete`, then deletes them
- Returns "DELETED_COUNT=" followed by count of deleted notes
- Linter skipped (no linter for .applescript files); parent directory /tmp was created

## Concepts
- AppleScript
- macOS Notes automation
- token storage cleanup
- HuggingFace API token
- script-based deletion with exclusion list

## Files
- `/tmp/delete_hf2.applescript`
- `/private/tmp/delete_hf2.applescript`

_Importance: 4 · Confidence: 1_
