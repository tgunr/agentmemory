---
type: file_edit
title: Update convert function in fix_cp857_names.py
description: Implementing manual mapping for broken character conversions
resource: agentmemory://observation/obs_mw8e0vin_0dd8e43cb959
tags: ["character encoding", "CP857", "string replacement", "manual mapping", "file_edit"]
timestamp: 2026-11-08T22:12:09.740790+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 5
confidence: 1
---
# Summary

The conversion logic was updated to check for specific known broken character sequences via a manual mapping before proceeding to standard replacement logic. This helps handle edge cases in CP857 encoding conversions.

## Facts
- The convert function now iterates through a MANUAL mapping dictionary.
- If a broken string is found in the name, it is replaced with the repaired version.
- The function returns the repaired name and None upon a successful manual match.

## Concepts
- character encoding
- CP857
- string replacement
- manual mapping

## Files
- `/Users/davec/.hermes/cache/scratch/fix_cp857_names.py`

_Importance: 5 · Confidence: 1_
