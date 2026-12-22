---
type: file_edit
title: Patched enabled-key logic to always enable permanent servers
description: Modified /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
resource: agentmemory://observation/obs_mtfa7qll_e622cafa02f9
tags: ["YAML config patching", "enabled flag logic", "permanent servers", "Python script modification", "file_edit"]
timestamp: 2026-08-30T04:00:47.717027+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A patch updated the insertion logic for a missing `enabled:` key in apply_classify.py so that servers listed in PERMANENT_SERVERS are always assigned enabled:true, independent of enabled_set. A clarifying comment was added. The edit succeeded with no lint errors.

## Facts
- File modified: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
- Logic changed: `new_val` now evaluates `true` if `current_server in enabled_set or current_server in PERMANENT_SERVERS`, previously only checked `enabled_set`
- Added comment: "Permanent servers always get enabled:true."
- Patch applied successfully; lint status ok

## Concepts
- YAML config patching
- enabled flag logic
- permanent servers
- Python script modification

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_
