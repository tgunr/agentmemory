---
type: file_edit
title: Improve encoding fallback logic in CP857 fix script
description: Updating character encoding handling for legacy name recovery
resource: agentmemory://observation/obs_mw8e0hyl_b7688c4bc5a2
tags: ["character encoding", "CP1254", "CP1250", "CP857", "UnicodeEncodeError", "C1 control bytes", "file_edit"]
timestamp: 2026-11-08T22:11:52.170313+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 5
confidence: 1
---
# Summary

The script was patched to include an intermediate encoding attempt using CP1250. This addresses edge cases where character sets are mixed, ensuring better recovery for legacy names before falling back to raw byte preservation.

## Facts
- Added a fallback to CP1250 encoding when CP1254 encoding fails.
- Retained existing C1 control byte preservation logic (0x80-0x9F) for CP857 recovery.
- Addresses issues where mixed CP1254/CP1250 decoding occurs in legacy data.

## Concepts
- character encoding
- CP1254
- CP1250
- CP857
- UnicodeEncodeError
- C1 control bytes

## Files
- `/Users/davec/.hermes/cache/scratch/fix_cp857_names.py`

_Importance: 5 · Confidence: 1_
