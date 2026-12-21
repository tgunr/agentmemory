---
type: FileRead
title: Read config loaders _load_cfg_raw and _load_cfg in server.py
description: Lines 4345-4399 of tui_gateway/server.py (17542 lines total)
resource: agentmemory://observation/obs_mtf7ucyh_8893acd8c13e
tags: ["config caching", "write-back round-trip", "managed overlay", "environment variable expansion", "per-session profile override", "layout of config precedence", "read-side pipeline", "DEFAULT_CONFIG merge", "fileread"]
timestamp: 2026-08-30T02:54:24.278254+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 6
confidence: 1
---
# Summary

The agent read the config-loading primitives in tui_gateway/server.py to inspect how profile config.yaml files are read, cached, and saved. The central invariant is a strict split: _load_cfg_raw is the raw write-back primitive (no overlay, no env expansion, no default merge), while _load_cfg is the behavioral read that layers the managed overlay and ${ENV_VAR} expansion. The cache is keyed by resolved path plus mtime under a lock so multiple profiles don't clobber each other.

## Facts
- _load_cfg_raw() reads the active profile's config.yaml exactly as written; it is only legal for read→mutate→_save_cfg round-trips and raw-file inspection
- Merging defaults, the managed overlay, or ${VAR} expansion in _load_cfg_raw would be persisted to the user's file on the next save
- _load_cfg_raw honors a per-session profile override via get_hermes_home_override() (see session.resume), else falls back to _hermes_home
- Config path resolves to Path(home) / "config.yaml"; disk reads go through hermes_cli.config.read_user_config_raw
- Cache is module globals _cfg_cache, _cfg_mtime, _cfg_path guarded by _cfg_lock; cache hits require matching cache, mtime, and resolved path, and return a deepcopy
- Cache stores the RAW user config (no managed overlay) so _save_cfg never persists managed values into the user file; overlay is applied on read-side returns
- Missing config file yields an empty dict {}; any exception is swallowed and {} returned
- _load_cfg() is the behavioral read: applies managed overlay plus ${ENV_VAR} expansion on top of _load_cfg_raw, without the DEFAULT_CONFIG merge
- _load_cfg deliberately omits DEFAULT_CONFIG merge because callers treat a missing key as "unset", apply their own defaults, and rely on _load_cfg() == {} sentinels
- _load_cfg() result must not be passed to _save_cfg; use _load_cfg_raw() for write-back round-trips
- _load_cfg mirrors the read-side pipeline of hermes_cli.config.load_config_readonly
- File is 734093 bytes and was truncated at line 4399; next offset is 4400

## Concepts
- config caching
- write-back round-trip
- managed overlay
- environment variable expansion
- per-session profile override
- layout of config precedence
- read-side pipeline
- DEFAULT_CONFIG merge

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 6 · Confidence: 1_
