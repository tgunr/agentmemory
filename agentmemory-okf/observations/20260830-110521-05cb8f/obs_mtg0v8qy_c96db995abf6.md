---
type: FileRead
title: Read end of am_to_basic_memory.py session export logic
description: Lines 190-230 of /Users/davec/.hermes/scripts/am_to_basic_memory.py
resource: agentmemory://observation/obs_mtg0v8qy_c96db995abf6
tags: ["Python file I/O", "idempotent note migration", "slugify filename collision handling", "dry-run mode", "fileread"]
timestamp: 2026-08-30T16:26:54.342739+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 3
confidence: 1
---
# Summary

Read the final section of am_to_basic_memory.py, which contains the main loop for converting AM sessions into basic memory markdown notes. The logic handles idempotent skips, filename collisions via sid fallback, dry-run previews, and writes notes with UTF-8 encoding before printing a summary of written, skipped, and no-content counts.

## Facts
- Iterates over filtered "good" sessions and writes each to a markdown note file
- Idempotency check: skips sessions whose sid already exists in existing notes unless args.force is set
- Filename collision handling: if slug filename exists and session is not already known, falls back to sid.md
- Supports dry-run mode that prints note preview instead of writing files
- Prints summary counts: written, skipped idempotent, and no-content rendered_none
- Returns exit code 0 from main()

## Concepts
- Python file I/O
- idempotent note migration
- slugify filename collision handling
- dry-run mode

## Files
- `/Users/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 3 · Confidence: 1_
