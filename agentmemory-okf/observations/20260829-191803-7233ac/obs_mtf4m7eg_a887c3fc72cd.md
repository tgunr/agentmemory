---
type: file_edit
title: Fix missing_enabled computed after mutation in apply_classify.py
description: Move missing_enabled capture to pre-mutation point in the flips loop
resource: agentmemory://observation/obs_mtf4m7eg_a887c3fc72cd
tags: ["bug fix ordering dependency", "mutation side effect", "YAML config preservation", "file_edit"]
timestamp: 2026-08-30T01:24:04.979023+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 6
confidence: 1
---
# Summary

The patch fixes a bug where servers lacking an `enabled:` key were silently left enabled. Previously missing_enabled was derived after the loop by checking `"enabled" not in d`, but the loop already inserted the key during mutation, so the set was always empty. Capturing missing_enabled inside the loop before mutation ensures those servers get an inserted enabled line.

## Facts
- File: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
- Original code computed missing_enabled after the loop using flips_by_name, but by then d["enabled"] had already been set, making "enabled" in d True, so missing_enabled was always empty.
- Fix initializes missing_enabled = set() before loop and adds name when has_key is False, computed pre-mutation.
- Removed now-unused flips_by_name set comprehension.

## Concepts
- bug fix ordering dependency
- mutation side effect
- YAML config preservation

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 6 · Confidence: 1_
