---
type: Search
title: Searched tools/*.py for check_fn and dependency patterns
description: Pattern: def check_|_check_fn|system dependency|not met|requires across 60 Python files
resource: agentmemory://observation/obs_mtbjx2i4_38edf67f7e0d
tags: ["check_fn caching", "dependency checking", "registry pattern", "Python threading lock", "requires_env", "search"]
timestamp: 2026-08-27T13:21:21.384800+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

A search across Python tool files for dependency checking and check_fn patterns returned 60 matches. The most significant finding is in tools/registry.py, which implements a threaded, LRU-bounded cache for check_fn results with pruning and invalidation functions. Other files show related patterns including API key checks, OAuth browser requirements, and requires_env declarations.

## Facts
- Search found 60 total matches across multiple tools/*.py files
- tools/registry.py contains extensive check_fn caching infrastructure (lines 275-425+)
- registry.py defines _check_fn_cache, _check_fn_last_good dicts with _check_fn_cache_lock threading lock
- registry.py functions include no_cache_check_fn, _prune_check_fn_caches, check_fn_cache_scope, _run_check_fn_uncached, _check_fn_cached, invalidate_check_fn_cache
- Other files with matches: openrouter_client.py (check_api_key), browser_cdp_tool.py, mcp_oauth.py (OAuth browser requirements), plugin_guard.py (requires_env), tirith_security.py (check_command_security)
- Matches are output in path-grouped format: file path followed by indented line: content rows

## Concepts
- check_fn caching
- dependency checking
- registry pattern
- Python threading lock
- requires_env

## Files
- `tools/registry.py`
- `tools/openrouter_client.py`
- `tools/browser_cdp_tool.py`
- `tools/terminal_hints.py`
- `tools/subagent_worktree.py`
- `tools/mcp_oauth.py`
- `tools/fuzzy_match.py`
- `tools/plugin_guard.py`
- `tools/skills_hub.py`
- `tools/tirith_security.py`
- `tools/skills_sync.py`

_Importance: 5 · Confidence: 1_
