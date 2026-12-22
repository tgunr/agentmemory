---
type: Search
title: Searched tool_backend_helpers.py for gateway entitlement functions
description: Pattern matched def managed_nous_tools_enabled at line 18; results truncated
resource: agentmemory://observation/obs_mudtoxcl_5ac634856c5e
tags: ["Nous Tool Gateway entitlement", "managed_nous_tools_enabled", "search"]
timestamp: 2026-09-23T08:10:12.307108+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

Searched for gateway-related function definitions in tool_backend_helpers.py. Found managed_nous_tools_enabled, which acts as a coarse entitlement gate for the Nous Tool Gateway, failing closed on errors without blocking startup. Results were truncated, so additional matches may exist beyond the visible portion.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/tools/tool_backend_helpers.py
- Pattern: def read_selection|NOUS_MANAGED_PROVIDER\s*=|def selection_error|def managed_nous_tools_enabled
- Match found: def managed_nous_tools_enabled(*, force_fresh: bool = False) -> bool at line 18
- Function docstring describes coarse gate for Nous Tool Gateway entitlement (paid Portal access OR live free pool), fails closed on unknown/error
- Relevant constants: _DEFAULT_BROWSER_PROVIDER="local", _DEFAULT_MODAL_MODE="auto", _VALID_MODAL_MODES={"auto","direct","managed"}
- Imports include logging, os, Path, typing, utils.is_truthy_value
- Search results truncated; total_count_is_lower_bound true, use offset=20 for more

## Concepts
- Nous Tool Gateway entitlement
- managed_nous_tools_enabled

## Files
- `/Users/davec/.hermes/hermes-agent/tools/tool_backend_helpers.py`

_Importance: 5 · Confidence: 1_
