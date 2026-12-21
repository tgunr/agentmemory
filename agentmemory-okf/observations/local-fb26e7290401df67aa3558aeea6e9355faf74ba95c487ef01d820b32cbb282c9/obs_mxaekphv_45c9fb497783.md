---
type: Search
title: Search files failed: directory not found
description: search_files on /Users/davec/.hermes/apps/desktop
resource: agentmemory://observation/obs_mxaekphv_45c9fb497783
tags: ["file search", "directory not found error", "search"]
timestamp: 2026-12-05T12:42:49.747871+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 2
confidence: 1
---
# Summary

A search_files tool call attempted to find files matching "project.*popup|popup.*project" in /Users/davec/.hermes/apps/desktop but failed because the directory does not exist. The search returned zero results with a path-not-found error after 79ms.

## Facts
- Tool: search_files
- Searched path: /Users/davec/.hermes/apps/desktop
- Pattern: project.*popup|popup.*project
- Error: Path not found: /Users/davec/.hermes/apps/desktop
- Duration: 79ms
- Task ID: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9

## Concepts
- file search
- directory not found error

## Files
- `/Users/davec/.hermes/apps/desktop`

_Importance: 2 · Confidence: 1_
