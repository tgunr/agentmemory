---
type: CommandRun
title: Kanban decomposer assignee normalization
description: Inspected hermes_cli/kanban_decompose.py assignee handling
resource: agentmemory://observation/obs_mupvjetv_1adf2468f6b6
tags: ["Kanban decomposition", "assignee routing", "profile roster", "default_assignee fallback", "Python validation", "commandrun"]
timestamp: 2026-10-01T18:35:08.368588+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 2
confidence: 1
---
# Summary

Inspected kanban_decompose.py to understand how decomposed tasks are assigned to agent profiles. The code validates assignee choices against the profile roster and falls back to default_assignee, with no child task left unassigned as None. This routing logic determines which profile executes each Kanban subtask.

## Facts
- _normalize_assignee_choice is defined at line 184 and returns default_assignee when assignee is not a non-empty string or is not in valid_names; otherwise it returns the stripped chosen name.
- Documentation states unknown assignees are rewritten to default_assignee and a child never ends up with assignee None.
- _load_routing at line 204 loads orchestrator_profile and default_assignee via _resolve_profile_from_cfg, using root_assignee as fallback.
- When a task has no assignee, the parsed assignee is normalized with routing.default_assignee and routing.valid_names at lines 224-227.
- The decomposer prompt includes available profile assignees and a default assignee line around lines 102-105; the root assignee context is described around lines 131-136.
- Task output fields use assignee as a profile name from the roster or null for default, per lines 57 and 86.

## Concepts
- Kanban decomposition
- assignee routing
- profile roster
- default_assignee fallback
- Python validation

## Files
- `~/.hermes/hermes-agent/hermes_cli/kanban_decompose.py`

_Importance: 2 · Confidence: 1_
