---
type: CommandRun
title: Git status fails with Resource deadlock avoided
description: Execution of reproduction script for GitKraken-packaged git
resource: agentmemory://observation/obs_mxolz1o1_518ff78c6c43
tags: ["Resource deadlock avoided", "mmap failure", "git status porcelain v2", "git-lfs", "commandrun"]
timestamp: 2026-12-15T11:18:42.481250+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 7
confidence: 1
---
# Summary

A reproduction script was run to simulate GitKraken's git environment. The operation failed because git could not mmap files due to a "Resource deadlock avoided" error, suggesting a filesystem or concurrency conflict during indexing.

## Facts
- The command `git status --porcelain=v2` failed with exit code 128.
- Multiple indexing errors occurred: "error: read error while indexing ... Resource deadlock avoided".
- A fatal error was reported: "fatal: mmap failed: Resource deadlock avoided".
- The failure occurs when using the packaged Git binary from `/Applications/GitKraken.app/Contents/Resources/app.asar.unpacked/git/bin/git`.
- The error is associated with `mmap` operations during file indexing.

## Concepts
- Resource deadlock avoided
- mmap failure
- git status porcelain v2
- git-lfs

## Files
- `app/src/search/command_search/ai_queries/ai_queries_data_source.rs`
- `app/src/search/command_search/ai_queries/ai_queries_search_item.rs`
- `app/src/search/command_search/ai_queries/mod.rs`
- `app/src/search/command_search/env_var_collections/env_var_collection_search_item.rs`
- `app/src/search/command_search/env_var_collections/env_var_collections_data_source.rs`
- `app/src/search/command_search/env_var_collections/mod.rs`
- `app/src/search/command_search/history/history_data_source.rs`
- `app/src/search/command_search/history/history_search_item.rs`
- `app/src/search/command_search/history/mod.rs`
- `app/src/search/command_search/history/rank.rs`
- `app/src/search/command_search/history/rank_tests.rs`
- `app/src/search/command_search/mod.rs`
- `app/src/search/command_search/projects/mod.rs`
- `app/src/search/command_search/projects/project_data_source.rs`
- `app/src/search/command_search/projects/project_search_item.rs`
- `app/src/search/command_search/searcher.rs`

_Importance: 7 · Confidence: 1_
