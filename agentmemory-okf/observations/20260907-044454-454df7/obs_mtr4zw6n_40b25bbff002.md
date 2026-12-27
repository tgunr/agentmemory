---
type: file_edit
title: Prepend BASE to API search URL
description: Fix search endpoint path to use BASE prefix
resource: agentmemory://observation/obs_mtr4zw6n_40b25bbff002
tags: ["API base URL", "frontend routing", "search endpoint", "file_edit"]
timestamp: 2026-09-07T11:07:57.731138+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 4
confidence: 1
---
# Summary

The search function's apiCall was updated to prepend the BASE constant to the /api/search path, ensuring requests target the correct backend base URL. This is a small frontend routing fix.

## Facts
- Modified /tmp/apple-all-deploy/index.html
- Changed apiCall from /api/search?term=... to BASE + /api/search?term=...
- Edit occurred around line 143 in the search function
- Lint skipped because no linter for .html files

## Concepts
- API base URL
- frontend routing
- search endpoint

## Files
- `/tmp/apple-all-deploy/index.html`

_Importance: 4 · Confidence: 1_
