---
type: FileRead
title: Config read/write primitives in server.py
description: Lines 3830-3912 of /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
resource: agentmemory://observation/obs_mta0gjjs_d8269f2383b0
tags: ["config read/write separation", "managed overlay", "environment variable expansion", "config caching with mtime invalidation", "fileread"]
timestamp: 2026-08-26T11:28:51.445226+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 6
confidence: 1
---
# Summary

Read the config layer of the TUI gateway server, revealing a strict separation between raw user config persistence (cached and saved verbatim) and behavioral reads that layer managed overlays and env var expansion on top. This prevents administrator-managed values from being accidentally written into the user's config.yaml during save round-trips.

## Facts
- _load_cfg_raw() reads config.yaml exactly as written from the resolved hermes home path, honoring per-session profile override via get_hermes_home_override(); caches raw data globally keyed on resolved path under _cfg_lock
- _load_cfg() applies managed overlay (_apply_managed) and ${VAR} env expansion on top of the raw read, but does NOT merge defaults and must not be passed to _save_cfg
- _apply_managed() overlays administrator-pinned managed_scope values (skin, reasoning_effort, service_tier, provider_routing) read-side only, fail-open
- Design invariant: raw user config is what gets cached and written back by _save_cfg; managed/expanded values are applied read-side only to avoid persisting them into the user's file
- Imports used: hermes_cli.config.read_user_config_raw, hermes_cli.config._expand_env_vars, hermes_cli.managed_scope.apply_managed_overlay
- _save_cfg(cfg) begins at line 3912 but was truncated in the output

## Concepts
- config read/write separation
- managed overlay
- environment variable expansion
- config caching with mtime invalidation

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 6 · Confidence: 1_
