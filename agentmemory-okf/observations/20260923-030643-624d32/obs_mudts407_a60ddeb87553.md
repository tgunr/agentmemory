---
type: CommandRun
title: grep read_selection and selection_exists in tool_backend_helpers.py
description: Inspected provider selection logic lines 214-259
resource: agentmemory://observation/obs_mudts407_a60ddeb87553
tags: ["config.yaml provider selection", "backend provider registry", "legacy gateway shim", "commandrun"]
timestamp: 2026-09-23T08:12:40.901832+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

Ran grep to extract read_selection and selection_exists from tool_backend_helpers.py. These functions determine the persisted tool provider selection from raw config.yaml, with read_selection returning the active provider name or None, and selection_exists detecting any prior selection signal including web keys. The REMOVED_BACKENDS map provides startup config validation for removed backends.

## Facts
- read_selection(section: str) -> str | None defined at line 214 in tool_backend_helpers.py
- Reads RAW config.yaml so key presence means actually written, not schema default; never raises
- Legacy shim: use_gateway: true maps to NOUS_MANAGED_PROVIDER ("nous") regardless of name key
- selection_exists(section: str) -> bool at line 235; true when ANY selection signal was ever written, including per-capability web keys
- REMOVED_BACKENDS registry declared at line 249, currently empty; Tavily removal (#99199) introduced it, reverted by #99731 restore

## Concepts
- config.yaml provider selection
- backend provider registry
- legacy gateway shim

## Files
- `/Users/davec/.hermes/hermes-agent/tools/tool_backend_helpers.py`

_Importance: 5 · Confidence: 1_
