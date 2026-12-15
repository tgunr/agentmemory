---
type: CommandRun
title: File access probe for deadlocks
description: Running probe script and checking file metadata/xattrs
resource: agentmemory://observation/obs_mxolzqsz_2da1560186ec
tags: ["Resource deadlock avoided", "errno 11", "mmap error", "file system deadlock", "commandrun"]
timestamp: 2026-12-15T11:19:15.059171+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 8
confidence: 1
---
# Summary

A probe script was executed to investigate file access issues. Several key search-related files are throwing 'Resource deadlock avoided' errors during read and mmap operations, suggesting a file system or concurrency lock issue.

## Facts
- app/src/search/command_search/searcher.rs returns OSError errno=11 (Resource deadlock avoided) on read and mmap.
- app/src/search/mod.rs returns OSError errno=11 (Resource deadlock avoided) on read and mmap.
- app/src/search/search_bar.rs returns OSError errno=11 (Resource deadlock avoided) on read and mmap.
- Other files in the search directory (ai_queries_data_source.rs, mod.rs, data_source.rs) are accessible without error.

## Concepts
- Resource deadlock avoided
- errno 11
- mmap error
- file system deadlock

## Files
- `~/Desktop/OpenWarp/app/src/search/command_search/searcher.rs`
- `~/Desktop/OpenWarp/app/src/search/mod.rs`
- `~/Desktop/OpenWarp/app/src/search/search_bar.rs`
- `~/Desktop/OpenWarp/app/src/search/command_search/ai_queries/ai_queries_data_source.rs`
- `~/Desktop/OpenWarp/app/src/search/command_search/mod.rs`
- `~/Desktop/OpenWarp/app/src/search/ai_context_menu/rules/data_source.rs`

_Importance: 8 · Confidence: 1_
