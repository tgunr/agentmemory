---
type: file_edit
title: Remove KW_ONLY marker from dataclass field
description: agent/pet/render.py
resource: agentmemory://observation/obs_mugdd3fu_b173d934a9ef
tags: ["dataclass", "KW_ONLY", "keyword-only argument", "file_edit"]
timestamp: 2026-09-25T02:56:24.997712+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

A patch removed the `_: KW_ONLY` marker from a dataclass in render.py, eliminating the keyword-only enforcement for the `mode` field. The lint check passed successfully after the edit.

## Facts
- Removed `_: KW_ONLY` line between `spritesheet: str | Path` and `mode: str = "unicode"` in render.py
- Change makes `mode` parameter no longer keyword-only in the dataclass
- Lint status: ok
- File path: /Users/davec/.hermes/hermes-agent/agent/pet/render.py

## Concepts
- dataclass
- KW_ONLY
- keyword-only argument

## Files
- `/Users/davec/.hermes/hermes-agent/agent/pet/render.py`

_Importance: 4 · Confidence: 1_
