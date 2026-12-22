---
type: Search
title: Search for shell command patterns failed - src path not found
description: post_tool_call hook, search_files tool
resource: agentmemory://observation/obs_muflww0y_3cff4c3906be
tags: ["file search", "path not found error", "search"]
timestamp: 2026-09-24T14:07:59.260820+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 2
confidence: 1
---
# Summary

A file search was attempted in the "src" directory looking for shell command patterns, but the path "src" does not exist, resulting in zero results and a path-not-found error.

## Facts
- Tool: search_files
- Searched path: src
- Pattern: bang_shell|!cmd|/shell|shell command
- Error: Path not found: src
- Total count: 0

## Concepts
- file search
- path not found error

## Files
- `src`

_Importance: 2 · Confidence: 1_
