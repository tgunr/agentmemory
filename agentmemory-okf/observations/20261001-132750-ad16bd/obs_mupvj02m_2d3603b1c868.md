---
type: Search
title: Search for auto_decompose references in hermes_cli
description: Searched kanban_db_dispatch.py and all hermes_cli/*.py files
resource: agentmemory://observation/obs_mupvj02m_2d3603b1c868
tags: ["auto-decompose", "kanban dispatch", "grep search", "search"]
timestamp: 2026-10-01T18:34:49.241465+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 2
confidence: 1
---
# Summary

A grep search was run to locate where the "auto_decompose" feature is referenced in the hermes_cli codebase. The term appears in config_defaults.py and kanban_diagnostics.py but not in kanban_db_dispatch.py, indicating the dispatch file does not directly reference auto-decompose logic.

## Facts
- grep for "auto_decompose" in hermes_cli/kanban_db_dispatch.py returned no matches (empty output before file list)
- grep for "auto_decompos" across hermes_cli/*.py found matches in hermes_cli/config_defaults.py and hermes_cli/kanban_diagnostics.py
- Command executed in /Users/davec/.hermes/hermes-agent

## Concepts
- auto-decompose
- kanban dispatch
- grep search

## Files
- `hermes_cli/config_defaults.py`
- `hermes_cli/kanban_diagnostics.py`
- `hermes_cli/kanban_db_dispatch.py`

_Importance: 2 · Confidence: 1_
