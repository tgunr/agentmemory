---
type: Search
title: Grep for _aux definitions in hermes-cli codebase
description: Searched hermes-cli Python files for auxiliary-related function definitions
resource: agentmemory://observation/obs_mwgxvdxg_3d40ed58b0fd
tags: ["auxiliary configuration", "grep code search", "_aux helper functions", "search"]
timestamp: 2026-11-14T21:49:55.390096+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 3
confidence: 1
---
# Summary

The agent searched the hermes-cli codebase for _aux-related definitions using grep. It found auxiliary configuration functions spread across four files, with the largest concentration in main_provider_setup.py defining helpers like _aux_effort_word, _aux_task_cfg, _aux_task_cfg_for_display, _aux_task_display_name, _aux_task_takes_reasoning, and _aux_config_menu.

## Facts
- Command ran from /Users/davec/.hermes/hermes-agent
- Found def _aux(timeout, *, reasoning_effort=True, **extra) in hermes_cli/config_defaults_auxiliary.py:4
- Found auxiliary references in hermes_cli/config_migrations.py around line 399-401
- Found _aux_slot_explicit in hermes_cli/kanban_diagnostics.py:195
- Found multiple _aux_* functions in hermes_cli/main_provider_setup.py including _aux_effort_word, _aux_task_cfg, _aux_task_cfg_for_display, _aux_task_display_name, _aux_task_takes_reasoning, _aux_config_menu
- Exit code 0, no errors

## Concepts
- auxiliary configuration
- grep code search
- _aux helper functions

## Files
- `hermes_cli/config_defaults_auxiliary.py`
- `hermes_cli/config_migrations.py`
- `hermes_cli/kanban_diagnostics.py`
- `hermes_cli/main_provider_setup.py`

_Importance: 3 · Confidence: 1_
