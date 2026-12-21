---
type: file_edit
title: Refactor idempotency check in am_to_basic_memory.py
description: Patch applied to /Users/davec/.hermes/scripts/am_to_basic_memory.py
resource: agentmemory://observation/obs_mtg0pchx_0ce424b5e22c
tags: ["idempotency", "frontmatter parsing", "file collision handling", "am_session", "file_edit"]
timestamp: 2026-08-30T16:22:19.264828+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

A patch refactored the idempotency logic in am_to_basic_memory.py. Instead of checking each candidate output file individually against its frontmatter, the script now scans all existing .md notes once to build an am_session id-to-path map, then performs constant-time lookups. This also resolves ambiguity where a note's filename could be either a slug or the session id, while preserving existing collision fallback behavior.

## Facts
- Replaced per-file idempotency check with a pre-built map: am_session id -> existing note path, constructed by scanning OUT_DIR .md files once and regex-extracting ^am_session: (\S+)
- Lookup changed from reading each candidate file and testing f"am_session: {sid}" in head to O(1) sid in existing
- Filename collision handling preserved: if slug-based .md exists and session isn't already matched, fall back to sid.md
- Dry-run print now uses slugify(title) + ".md" instead of the fname variable
- Comment updated to note filename may be slug OR sid, so don't guess which
- Patch success: true, lint status: ok

## Concepts
- idempotency
- frontmatter parsing
- file collision handling
- am_session

## Files
- `/Users/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 5 · Confidence: 1_
