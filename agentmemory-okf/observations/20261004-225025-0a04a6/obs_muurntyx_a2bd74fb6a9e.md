---
type: Search
title: Search for sys.argv = ['-c'] pattern returns no visible matches
description: post_tool_call hook for search_files in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muurntyx_a2bd74fb6a9e
tags: ["sys.argv manipulation", "hidden file exclusion in search", "search"]
timestamp: 2026-10-05T04:45:27.031538+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 3
confidence: 1
---
# Summary

The agent searched for code that overrides sys.argv with ['-c'] in the hermes-agent directory. The search returned zero matches in visible files, with one match excluded because it resides in a hidden CPython runtime directory under .hermes-runtime.

## Facts
- Searched pattern: sys\.argv\s*=\s*\['-c'\]
- Search path: /Users/davec/.hermes/hermes-agent
- Result: 0 matches in visible files
- 1 match exists in hidden/gitignored file: /Users/davec/.hermes/hermes-agent/.hermes-runtime/python/generation-1785849147-68211-7e500cd2/cpython-3.11.15-macos-aarch64-none/lib/python3.11/idlelib/pyshell.py
- Hidden file matches are excluded by default

## Concepts
- sys.argv manipulation
- hidden file exclusion in search

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes-runtime/python/generation-1785849147-68211-7e500cd2/cpython-3.11.15-macos-aarch64-none/lib/python3.11/idlelib/pyshell.py`

_Importance: 3 · Confidence: 1_
