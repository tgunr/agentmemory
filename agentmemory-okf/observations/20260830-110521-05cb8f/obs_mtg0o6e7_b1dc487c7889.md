---
type: file_edit
title: Fix session title retrieval in AM to Basic Memory script
description: Patched /Users/davec/.hermes/scripts/am_to_basic_memory.py to use safe_summary helper
resource: agentmemory://observation/obs_mtg0o6e7_b1dc487c7889
tags: ["Python safe dictionary access", "helper function abstraction", "session metadata processing", "Basic Memory export script", "file_edit"]
timestamp: 2026-08-30T16:21:24.699151+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

A patch updated how the script extracts session titles so it uses the safe_summary helper instead of directly indexing a nested summary dictionary. This likely prevents errors when the summary structure is missing or malformed.

## Facts
- Replaced direct nested access s.get("summary", {}).get("title") with safe_summary(s).get("title")
- Change is around line 176 in the loop processing sessions, inside the variable assignment for title
- sid is still obtained via s.get("id") and used as fallback title
- Lint check passed with no output
- File modified: /Users/davec/.hermes/scripts/am_to_basic_memory.py

## Concepts
- Python safe dictionary access
- helper function abstraction
- session metadata processing
- Basic Memory export script

## Files
- `/Users/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 4 · Confidence: 1_
