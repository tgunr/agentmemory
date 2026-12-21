---
type: file_edit
title: Updated render_note to use safe_summary helper
description: Patch to /Users/davec/.hermes/scripts/am_to_basic_memory.py replacing direct summary access
resource: agentmemory://observation/obs_mtg0nvzw_be80c62907a3
tags: ["Python", "render_note", "safe_summary", "note summary extraction", "dictionary access", "file_edit"]
timestamp: 2026-08-30T16:21:11.223276+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

A patch changed render_note so summary is produced by safe_summary(s) instead of reading the summary key directly. This centralizes summary extraction and avoids the previous default-to-empty-dictionary behavior. The edit applied cleanly and lint reported success.

## Facts
- Edited /Users/davec/.hermes/scripts/am_to_basic_memory.py
- In render_note(s), replaced summary = s.get("summary") or {} with summary = safe_summary(s)
- Previous behavior read the summary field directly from the input dictionary and defaulted to an empty dict when missing
- New behavior routes summary extraction through the safe_summary helper function
- Lint check passed with no output

## Concepts
- Python
- render_note
- safe_summary
- note summary extraction
- dictionary access

## Files
- `/Users/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 5 · Confidence: 1_
