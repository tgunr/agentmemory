---
type: FileRead
title: Config loading functions in server.py
description: Read lines 3311-3360 of tui_gateway/server.py showing _load_cfg_raw and _load_cfg
resource: agentmemory://observation/obs_mt4iezzt_5824edf6b389
tags: ["config loading", "write-back primitive", "managed overlay", "environment variable expansion", "profile override", "config caching", "fileread"]
timestamp: 2026-08-22T15:04:55.475604+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 6
confidence: 1
---
# Summary

Read the config loading layer of the Hermes TUI gateway server. The code separates raw disk reads (_load_cfg_raw) from behavioral reads (_load_cfg) that layer on managed overlay and env expansion. A global cache keyed by resolved config path prevents profile clobbering, and the raw-only cache ensures managed values never leak into the user's config.yaml on save.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/server.py, 15726 total lines, 655786 bytes
- _load_cfg_raw() reads config.yaml exactly as written (write-back primitive), caches raw user config keyed on resolved path
- Cache uses _cfg_lock, _cfg_cache, _cfg_mtime, _cfg_path globals; honors per-session profile override via get_hermes_home_override()
- _load_cfg() delegates to _load_cfg_raw then applies managed-scope overlay and ${ENV_VAR} expansion (read-side only), no DEFAULT_CONFIG merge
- Managed overlay values are never persisted to user's file because _save_cfg writes back the raw _cfg_cache
- Read truncated at line 3360; use offset=3361 to continue

## Concepts
- config loading
- write-back primitive
- managed overlay
- environment variable expansion
- profile override
- config caching

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 6 · Confidence: 1_
