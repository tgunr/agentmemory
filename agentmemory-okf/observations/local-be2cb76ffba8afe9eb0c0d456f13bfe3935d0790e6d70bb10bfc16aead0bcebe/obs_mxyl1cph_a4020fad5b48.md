---
type: CommandRun
title: Read kanban_diagnostics.py aux configuration logic
description: Viewed lines 180-240 and grepped for blocker/permission/workspace in Hermes CLI
resource: agentmemory://observation/obs_mxyl1cph_a4020fad5b48
tags: ["kanban diagnostics", "triage aux status", "aux slot configuration", "commandrun"]
timestamp: 2026-12-22T10:50:12.245271+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

The agent inspected kanban diagnostic rule implementations to understand how aux slot configuration and main model visibility are determined, likely for diagnosing triage/kanban issues. No errors occurred; the grep for blocker/permission/workspace returned no matches.

## Facts
- Command ran against /home/davec/.hermes/hermes-agent/hermes_cli/kanban_diagnostics.py
- Exit code 0, no error; output showed _runs_newest_first, _aux_slot_explicit, _main_model_visible, triage_aux_status functions
- _aux_slot_explicit returns True if aux slot provider is non-auto or model/base_url/api_key is set
- triage_aux_status reports auto_decompose, decomposer_explicit, specifier_explicit, main_model_visible; returns None when no config context

## Concepts
- kanban diagnostics
- triage aux status
- aux slot configuration

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_diagnostics.py`

_Importance: 4 · Confidence: 1_
