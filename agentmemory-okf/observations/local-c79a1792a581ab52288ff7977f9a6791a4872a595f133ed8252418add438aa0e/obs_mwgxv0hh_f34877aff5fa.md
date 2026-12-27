---
type: CommandRun
title: grep found compression config and merge conflict marker
description: Searched hermes_cli/config_defaults.py for skills_hub, compression._aux, context_length
resource: agentmemory://observation/obs_mwgxv0hh_f34877aff5fa
tags: ["configuration defaults", "merge conflict", "context_length resolution", "auxiliary compression config", "commandrun"]
timestamp: 2026-11-14T21:49:37.970889+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

A grep search revealed compression and skills_hub auxiliary config entries in config_defaults.py, including an unresolved merge conflict marker from commit 15578ef21 on line 764 related to registering auxiliary.compression.context_length. The config shows compression._aux accepts a context_length parameter, and documentation around lines 2019-2020 describes how context_length is resolved across model and per-model layers.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py
- Line 752: "compression": _aux(120, no_progress_timeout=None)
- Line 759: context_length only read for compression; agent_init reads auxiliary.compression.context_length
- Line 762: "compression": _aux(120, no_progress_timeout=None, context_length=None)
- Line 763: "skills_hub": _aux(30)
- Line 764 contains merge conflict marker: >>>>>>> 15578ef21 (chore(config): register auxiliary.compression.context_length)
- Lines 2019-2020: context_length semantics note about model.context_length and custom_providers per-model

## Concepts
- configuration defaults
- merge conflict
- context_length resolution
- auxiliary compression config

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 5 · Confidence: 1_
