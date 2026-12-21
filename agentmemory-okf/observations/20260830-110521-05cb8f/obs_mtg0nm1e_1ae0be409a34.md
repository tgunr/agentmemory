---
type: file_edit
title: Add safe_summary helper and refactor is_noise in am_to_basic_memory.py
description: Post-tool call observation from patch operation
resource: agentmemory://observation/obs_mtg0nm1e_1ae0be409a34
tags: ["defensive dictionary access", "code refactoring", "file_edit"]
timestamp: 2026-08-30T16:20:58.302803+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

A patch edit introduced a safe_summary helper function to safely extract the session summary as a dict, defaulting to {} when summary is not a dict. The is_noise function was refactored to use this helper, making title extraction more robust against non-dict summary values. Lint passed with no issues.

## Facts
- Added safe_summary(s) function that returns summary dict or {} if summary is not a dict
- Refactored is_noise(s) to use safe_summary(s).get("title", "") instead of s.get("summary", {}).get("title", "")
- File modified: /Users/davec/.hermes/scripts/am_to_basic_memory.py
- Lint status: ok, patch success: true

## Concepts
- defensive dictionary access
- code refactoring

## Files
- `/Users/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 5 · Confidence: 1_
