---
type: Search
title: Search for statusBarProject pattern timed out with case-insensitive matches
description: search_files over /Users/davec found 0 exact matches but 38 case-insensitive matches in 2 markdown bundle files
resource: agentmemory://observation/obs_mxaemp2k_962d4d5aa2a2
tags: ["file search", "case-insensitive pattern matching", "search timeout", "search"]
timestamp: 2026-12-05T12:44:22.508359+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 3
confidence: 1
---
# Summary

A case-sensitive search for "statusBarProject" under /Users/davec timed out after about 91 seconds with no exact matches, but returned 38 case-insensitive hits across two hermes bundle markdown files. The search skipped standard macOS protected directories to avoid privacy prompts, and results were truncated, suggesting the pattern casing may be incorrect or the scope too broad.

## Facts
- Tool: search_files, pattern: statusBarProject, path: /Users/davec
- Duration: 90626 ms, status: ok, no error
- Result: 0 exact matches, truncated due to search_timeout
- 38 case-insensitive matches in 2 files: /Users/davec/data/hermes-okf/bundle/20261010_125129_b40f5d.md and /Users/davec/data/consolidated-okf/bundle/hermes__20261010_125129_b40f5d.md
- macOS protected folders skipped: Desktop, Documents, Downloads, Library, Movies, Music, Pictures
- Hint suggests using offset=50 or narrowing with file_glob

## Concepts
- file search
- case-insensitive pattern matching
- search timeout

## Files
- `/Users/davec`
- `/Users/davec/data/hermes-okf/bundle/20261010_125129_b40f5d.md`
- `/Users/davec/data/consolidated-okf/bundle/hermes__20261010_125129_b40f5d.md`

_Importance: 3 · Confidence: 1_
