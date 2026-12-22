---
type: file_edit
title: Permanent servers forced to enabled=true in classify script
description: Modified /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
resource: agentmemory://observation/obs_mtfa7d1q_daef6942d69c
tags: ["file patching", "PERMANENT_SERVERS", "enabled flag logic", "file_edit"]
timestamp: 2026-08-30T04:00:30.156297+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A patch was applied to apply_classify.py to ensure permanent servers are always enabled and never disabled. The edit adds a PERMANENT_SERVERS check that forces new_val to "true" for those servers, while non-permanent servers retain the original enabled_set-based toggle logic. Lint passed with no errors.

## Facts
- Patch replaced the enabled: handling block in apply_classify.py
- If current_server is in PERMANENT_SERVERS, new_val is forced to "true"
- Otherwise, new_val remains "true" if current_server in enabled_set else "false"
- Lint status: ok, patch applied successfully
- Changed block is around line 200 of the script

## Concepts
- file patching
- PERMANENT_SERVERS
- enabled flag logic

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_
