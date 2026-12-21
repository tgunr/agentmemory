---
type: file_edit
title: Reordered CP1254/CP857 corruption marker check in name conversion
description: Patch moved the early-exit signal check before the decode attempt in fix_cp857_names.py
resource: agentmemory://observation/obs_mw8dywvo_bf7f46459227
tags: ["CP1254/CP857 character encoding corruption repair", "encoding/decoding", "file_edit"]
timestamp: 2026-11-08T22:10:38.194293+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 5
confidence: 1
---
# Summary

A patch reordered logic in convert() so the corruption-marker early return now precedes the CP1254-to-CP857 decode attempt, avoiding unnecessary encode/decode work on names that lack corruption markers. The change is purely behavioral reordering within the same function and passed lint cleanly.

## Facts
- Modified /Users/davec/.hermes/cache/scratch/fix_cp857_names.py
- Moved the "no CP1254/CP857 corruption marker" guard to run before the cp1254_bytes/cp857 decode block
- Patch applied successfully; lint status ok; no lint output
- Check tests for presence of SIGNALS characters or bytes in range 0x80-0x9F before attempting reversible decode

## Concepts
- CP1254/CP857 character encoding corruption repair
- encoding/decoding

## Files
- `/Users/davec/.hermes/cache/scratch/fix_cp857_names.py`

_Importance: 5 · Confidence: 1_
