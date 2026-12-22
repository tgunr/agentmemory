---
type: CommandRun
title: grep context_length references in tui_gateway
description: Searched tui_gateway/*.py for context_length usage in hermes-agent
resource: agentmemory://observation/obs_mvw8blr7_7b89301ef3d3
tags: ["context_length", "model context window", "session compression", "commandrun"]
timestamp: 2026-10-31T09:59:18.495578+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched for all occurrences of "context_length" across Python files in the tui_gateway directory of the hermes-agent project. The results show context_length is used in model switching, prompt turn construction, session compression logic, and synthetic turn initialization, indicating a distributed context window configuration system.

## Facts
- tui_gateway/model_switch.py lines 252-256: reads context_length from model config dict and passes as config_context_length
- tui_gateway/prompt_turn.py lines 713-721: imports get_model_context_length from agent.model_metadata and resolves context length per turn
- tui_gateway/session_compression.py line 19: filters keys starting with "compression." or key "model.context_length"
- tui_gateway/session_compression.py lines 99-166: handles deferred get_model_context_length resolution, updates cc.context_length and set_config_context_length
- tui_gateway/synthetic_turn.py line 51: sets self._config_context_length = 200_000 as default
- Command exit code: 0, no errors

## Concepts
- context_length
- model context window
- session compression

## Files
- `tui_gateway/model_switch.py`
- `tui_gateway/prompt_turn.py`
- `tui_gateway/session_compression.py`
- `tui_gateway/synthetic_turn.py`

_Importance: 5 · Confidence: 1_
