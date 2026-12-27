---
type: file_edit
title: Add canonical_am_id helper to AM-to-Basic-Memory converter
description: Patch inserted an ID normalization helper before render_note in the conversion script
resource: agentmemory://observation/obs_mtg0vqr9_2f06944edaa9
tags: ["Python helper functions", "regex string normalization", "idempotency", "am_session IDs", "Basic Memory daemon ID rewriting", "file_edit"]
timestamp: 2026-08-30T16:27:17.680948+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

A patch added canonical_am_id to the AM-to-Basic-Memory conversion script to normalize IDs before comparison. The helper removes non-alphanumeric characters, addressing Basic Memory's daemon rewriting of am_session IDs such as underscores, with the goal of preserving conversion idempotency. The edit linted successfully.

## Facts
- Patch succeeded and modified /Users/davec/.hermes/scripts/am_to_basic_memory.py.
- Added canonical_am_id(raw) immediately before render_note(s).
- canonical_am_id returns re.sub(r"[^a-zA-Z0-9]", "", str(raw or "")), stripping underscores and all other non-alphanumeric characters.
- The docstring says Basic Memory's daemon strips underscores from am_session ids, and both sides should be normalized so idempotency survives daemon rewrites.
- Lint status was ok; the tool warned the file had only been partially read and should be fully re-read before a future overwrite.

## Concepts
- Python helper functions
- regex string normalization
- idempotency
- am_session IDs
- Basic Memory daemon ID rewriting

## Files
- `/Users/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 4 · Confidence: 1_
