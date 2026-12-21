---
type: CommandRun
title: Grep reveals context_length handling in tui_gateway backend
description: No UI matches for context_max; backend resolves context length via model metadata and config overrides
resource: agentmemory://observation/obs_mvw8cbzh_7e5905a7c740
tags: ["context length resolution", "session compression", "model metadata", "commandrun"]
timestamp: 2026-10-31T09:59:52.489552+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 4
confidence: 1
---
# Summary

A recursive grep searched the TypeScript UI and Python gateway for context length configuration. The UI store and hooks have no context_max references, while the tui_gateway backend manages context_length through model metadata resolution, compression session state, and a synthetic turn default of 200,000 tokens.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent
- grep for "context_max" in ui-tui/src/store/*.ts and ui-tui/src/hooks/*.ts* returned no matches
- tui_gateway/prompt_turn.py lines 713-721 calls get_model_context_length and passes context_length to prompt building
- tui_gateway/session_compression.py reads model.context_length key, uses config_context_length_for_runtime and set_config_context_length around lines 99-166
- tui_gateway/synthetic_turn.py line 51 sets self._config_context_length = 200_000

## Concepts
- context length resolution
- session compression
- model metadata

## Files
- `tui_gateway/prompt_turn.py`
- `tui_gateway/session_compression.py`
- `tui_gateway/synthetic_turn.py`

_Importance: 4 · Confidence: 1_
