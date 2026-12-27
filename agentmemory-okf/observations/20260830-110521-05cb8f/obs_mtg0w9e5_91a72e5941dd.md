---
type: file_edit
title: Fix idempotency check to use canonical AM session id
description: am_to_basic_memory.py: match existing notes via canonical_am_id(sid)
resource: agentmemory://observation/obs_mtg0w9e5_91a72e5941dd
tags: ["idempotency", "canonical ID normalization", "AM session sync", "file_edit"]
timestamp: 2026-08-30T16:27:41.830744+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

The idempotency lookup was comparing the raw session id `sid` against the `existing` set, which could miss notes whose filenames were derived from a canonicalized form. Switching to `canonical_am_id(sid)` aligns the lookup key with how notes are actually stored, preventing duplicate note creation.

## Facts
- File edited: /Users/davec/.hermes/scripts/am_to_basic_memory.py
- Changed `already = sid in existing` to `already = canonical_am_id(sid) in existing` at line 199
- Idempotency check for existing notes with am_session id; filename may be slug OR sid
- Lint status: ok

## Concepts
- idempotency
- canonical ID normalization
- AM session sync

## Files
- `/Users/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 5 · Confidence: 1_
