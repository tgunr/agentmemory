---
type: FileRead
title: Read agentmemory plugin memory validation logic
description: Lines 468-495 of __init__.py via terminal sed command
resource: agentmemory://observation/obs_mxvxgr0s_60c472f73d17
tags: ["agent memory plugin", "memory validation logic", "Python", "fileread"]
timestamp: 2026-12-20T14:14:47.499759+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

Read lines 468-495 of the agentmemory plugin __init__.py to inspect the memory_save and memory_recall/smart-search argument validation logic. The code validates agentId length and wildcard restrictions, memory type enum, concepts/files list parsing, limit range, targetLayer enum, and sets includeLessons before routing to the search or smart-search API path.

## Facts
- Executed sed -n '468,495p' on ~/.hermes/profiles/develop/plugins/agentmemory/__init__.py
- memory_save validates type must be one of: pattern, preference, architecture, bug, workflow, fact
- concepts and files fields accept CSV text or array of strings, deduplicated and stripped
- limit must be integer 1-100; default is 10 for memory_recall, 5 for others
- targetLayer must be all, memory, or observation when present
- includeLessons defaults to False; path is search for recall, smart-search otherwise
- sync_turn method definition begins immediately after this block

## Concepts
- agent memory plugin
- memory validation logic
- Python

## Files
- `~/.hermes/profiles/develop/plugins/agentmemory/__init__.py`

_Importance: 4 · Confidence: 1_
