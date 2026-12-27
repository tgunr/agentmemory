---
type: CommandRun
title: grep finds list_provider_models usages in model_switch.py
description: Searched hermes_cli/model_switch.py for list_provider_models references
resource: agentmemory://observation/obs_mt9y0hbm_0b75f34de7be
tags: ["Python function import and call sites", "model provider catalog", "grep code search", "commandrun"]
timestamp: 2026-08-26T10:20:22.829884+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

A grep command located all references to list_provider_models in model_switch.py. The function is imported once and called twice with different provider arguments, but its definition is not in this file, indicating it is imported from another module. This matters for understanding model catalog switching logic in the Hermes CLI.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py
- list_provider_models imported at line 49
- list_provider_models(current_provider) called at line 1142
- list_provider_models(target_provider) called at line 1741
- No "def list_provider" definition found in this file (only import and call sites)

## Concepts
- Python function import and call sites
- model provider catalog
- grep code search

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py`

_Importance: 3 · Confidence: 1_
