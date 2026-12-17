---
type: CommandRun
title: Investigate _load_cfg memoization
description: Checking if configuration loading is cached
resource: agentmemory://observation/obs_mtf7u2tl_e9a49ce8aa98
tags: ["memoization", "configuration loading", "lru_cache", "caching pattern", "commandrun"]
timestamp: 2026-08-30T02:54:11.140707+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

The user searched for evidence of memoization (lru_cache or cache variables) for the _load_cfg function. The results suggest _load_cfg is a wrapper around _load_cfg_raw, but no explicit caching mechanism was immediately visible in the grep output.

## Facts
- _load_cfg is called frequently in hermes-agent/tui_gateway/methods_tools.py (lines 335, 500, 676, 736, 860, 1520)
- _load_cfg is defined in hermes-agent/tui_gateway/server.py at line 4386
- _load_cfg_raw is defined in hermes-agent/tui_gateway/server.py at line 4345
- Grep search for lru_cache or explicit cache variables returned no matches in the immediate grep scope

## Concepts
- memoization
- configuration loading
- lru_cache
- caching pattern

## Files
- `hermes-agent/tui_gateway/methods_tools.py`
- `hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
