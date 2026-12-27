---
type: FileRead
title: Read tui_gateway/server.py lines 13483-13532
description: Fuzzy cache constants, _resolve_name, and _list_repo_files docstring
resource: agentmemory://observation/obs_mt39wpw2_da1d21c99051
tags: ["fuzzy file finder cache", "git ls-files repository listing", "command name resolution", "fileread"]
timestamp: 2026-08-21T18:18:59.470490+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

Read a slice of the TUI gateway server.py covering command name resolution, paste/complete method sections, fuzzy-finder cache constants and lock, and the docstring for _list_repo_files which lists repo files via git ls-files scoped to a root directory. The file is large (15k lines) and the read was truncated, indicating more content follows.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
- Read 50 lines from offset 13483; total file is 15639 lines, 651321 bytes
- _resolve_name(name) delegates to hermes_cli.commands.resolve_command with exception fallback returning name unchanged
- Fuzzy cache config: TTL 5.0s, max 20000 files, exclusion set includes .git, node_modules, __pycache__, dist, build, target, and various cache dirs
- _fuzzy_cache is dict[str, tuple[float, list[str]]] guarded by threading.Lock
- _list_repo_files(root) uses git ls-files from rev-parse --show-toplevel and scopes results to root
- Read was truncated; hint suggests continuing at offset=13533

## Concepts
- fuzzy file finder cache
- git ls-files repository listing
- command name resolution

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 3 · Confidence: 1_
