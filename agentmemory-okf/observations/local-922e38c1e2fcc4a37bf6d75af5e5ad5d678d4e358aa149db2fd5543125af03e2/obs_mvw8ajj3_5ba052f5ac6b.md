---
type: Search
title: Search for context length usage in hermes_cli
description: Grep results for context window and length parameters
resource: agentmemory://observation/obs_mvw8ajj3_5ba052f5ac6b
tags: ["context length", "model metadata", "CLI mixins", "context pinning", "search"]
timestamp: 2026-10-31T09:58:28.954660+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 4
confidence: 1
---
# Summary

Searched the codebase for occurrences of "context_length", "context_window", and "max_context" to understand how the agent tracks and displays model context limits. The results show implementations in model detection, banner formatting, and CLI mixins.

## Facts
- The term "context_length" is used extensively across multiple hermes_cli files.
- azure_detect.py contains lookup_context_length() logic.
- cli_info_mixin.py and banner.py handle the display and formatting of context length.
- The agent configuration may allow pinning context length via _config_context_length.

## Concepts
- context length
- model metadata
- CLI mixins
- context pinning

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/azure_detect.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/banner.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_model_switch_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_session_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_status_bar_mixin.py`

_Importance: 4 · Confidence: 1_
