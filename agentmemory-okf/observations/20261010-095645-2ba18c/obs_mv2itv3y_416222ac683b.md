---
type: Search
title: Search for state and 8000-char constraints
description: Investigating character limits and state management patterns
resource: agentmemory://observation/obs_mv2itv3y_416222ac683b
tags: ["context window management", "character limits", "state machine", "context compression", "billing state", "search"]
timestamp: 2026-10-10T15:00:21.170558+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

Performed a codebase search to identify locations where character limits (specifically 8000) and state management are implemented. This reveals how the agent handles context window constraints and manages billing state in the TUI.

## Facts
- Multiple files use an 8000-character limit for context, pruning, or output clipping.
- `agent/context_compressor.py` manages `proactive_prune_min_result_chars` with a default of 8000.
- `tools/delegate_tool_results.py` uses `max_chars=8000` for extracting output tails.
- `contracts/profiles_vault_complete_foreign_subagents.py` references a 40-turn / 8000-char bound.
- `tui_gateway/billing_view.py` and `hermes_cli/cli_billing_mixin.py` heavily use a `state` object for billing workflows.

## Concepts
- context window management
- character limits
- state machine
- context compression
- billing state

## Files
- `/Users/davec/.hermes/hermes-agent/agent/context_compressor.py`
- `/Users/davec/.hermes/hermes-agent/tools/delegate_tool_results.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/billing_view.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_billing_mixin.py`

_Importance: 5 · Confidence: 1_
