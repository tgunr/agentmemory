---
type: Search
title: File search failed due to OS resource deadlock
description: search_files for "wall design" returned os error 11
resource: agentmemory://observation/obs_mxezn8nh_cecc04b28a5c
tags: ["ripgrep", "EDEADLK", "resource deadlock", "OS error 11", "file search", "search"]
timestamp: 2026-12-08T17:43:44.525963+00:00
source: agentmemory
session_id: local-87b19e787e0df075e2431149ef544ec9417eb902a6b4fdf37fd691383558340f
importance: 5
confidence: 1
---
# Summary

A file search for "wall design" failed with EDEADLK (Resource deadlock avoided) errors across multiple files in Legal and Marketing directories. The ripgrep backend encountered OS-level file locking conflicts, returning zero results despite the query. This indicates concurrent access or filesystem issues rather than a search pattern problem.

## Facts
- Tool: search_files with pattern "wall design", path ".", limit 30
- Error: Resource deadlock avoided (os error 11 / EDEADLK) from ripgrep
- Affected files include Legal/VA_Family_Business_Guide_v2.md and Marketing/ctc-logo/* assets
- Search returned total_count 0; status error; duration 208ms
- Task ID: local-87b19e787e0df075e2431149ef544ec9417eb902a6b4fdf37fd691383558340f

## Concepts
- ripgrep
- EDEADLK
- resource deadlock
- OS error 11
- file search

## Files
- `Legal/VA_Family_Business_Guide_v2.md`
- `Marketing/ctc-logo/gen3.py`
- `Marketing/ctc-logo/sheet.html`
- `Marketing/ctc-logo/README.md`
- `Marketing/ctc-logo/board.html`

_Importance: 5 · Confidence: 1_
