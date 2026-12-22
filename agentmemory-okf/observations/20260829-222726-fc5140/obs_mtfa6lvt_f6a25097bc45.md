---
type: file_edit
title: Added PERMANENT_SERVERS constant to apply_classify.py
description: Protected agentmemory from being disabled during /classify and /optimize applies
resource: agentmemory://observation/obs_mtfa6lvt_f6a25097bc45
tags: ["configuration protection", "permanent server enforcement", "config apply script", "file_edit"]
timestamp: 2026-08-30T03:59:54.948842+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A patch inserted a new PERMANENT_SERVERS set containing "agentmemory" into apply_classify.py, ensuring the agentmemory server is never disabled during config application. This enforces a user rule that agentmemory is permanent across both /classify and /optimize operations. The edit passed lint checks successfully.

## Facts
- Modified /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
- Added PERMANENT_SERVERS = {"agentmemory"} constant after the yaml import
- Comment explains agentmemory is permanent and always stays enabled:true even if a suggestion omits it
- Rule applies to both /classify and /optimize since they share this script
- Patch succeeded with lint status ok

## Concepts
- configuration protection
- permanent server enforcement
- config apply script

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_
