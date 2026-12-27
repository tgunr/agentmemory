---
type: file_edit
title: Added empty keyword filtering to include/exclude lists in filters.py
description: Patch applied to /home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/filters.py
resource: agentmemory://observation/obs_mxw2b0k2_42eb098c12de
tags: ["list comprehension filtering", "include/exclude keyword filtering", "Python string sanitization", "file_edit"]
timestamp: 2026-12-20T16:30:18.002213+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

A patch was applied to filters.py to sanitize the include and exclude keyword lists by removing empty or whitespace-only strings before matching. This prevents invalid keywords from being passed to _first_match and ensures cleaner filtering behavior in the opportunity scanner.

## Facts
- Tool: patch, status: ok, duration: 129ms
- Added: `include = [keyword for keyword in include if keyword and keyword.strip()]`
- Added: `exclude = [keyword for keyword in exclude if keyword and keyword.strip()]`
- Location: filters.py line ~64-66, before `excluded = _first_match(text, exclude)`
- Task ID: 3eee67bf-4fc3-4fe1-ae29-a918ecec4ac1
- Lint check passed, no errors

## Concepts
- list comprehension filtering
- include/exclude keyword filtering
- Python string sanitization

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/filters.py`

_Importance: 5 · Confidence: 1_
