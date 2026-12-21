---
type: CommandRun
title: Inspect kanban board.json and config defaults for roster knobs
description: No kanban section found in config_defaults.py; roster logic lives in kanban_decompose.py
resource: agentmemory://observation/obs_mupvvxxd_cf0aca96282c
tags: ["kanban board configuration", "profile roster", "auto-decompose", "assignee eligibility", "config defaults", "commandrun"]
timestamp: 2026-10-01T18:44:52.990638+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

The agent inspected the default kanban board metadata and searched for configuration knobs governing the eligible profile roster for auto-decomposition. No kanban keys exist in config_defaults.py; the roster is built dynamically by _build_roster() in kanban_decompose.py and injected into the decompose prompt. This matters for understanding whether assignee eligibility can be configured or is derived from available profiles.

## Facts
- Board "default" (slug: default, name: Default) has default_workdir /Users/davec/Work/spotlights/DXF and project_id p_770c6748, created_at 1790607391, archived false.
- sed over the range /^kanban/,/^}/ in hermes_cli/config_defaults.py returned nothing, indicating no kanban config block exists there.
- Roster/assignee reading is in hermes_cli/kanban_decompose.py: _build_roster() returns (roster_for_prompt, valid_assignee_names); docstring mentions the dispatcher's auto-decompose path reading the profile roster.
- Decompose prompt instructs the model to pick assignees from the roster by matching the task to the profile, or null for default; prompt placeholders at lines 103 ({roster}) and 156.
- Grep for roster, assignable, eligible_profiles, allowed_assignees found matches only in kanban_decompose.py, none in config_defaults.py.
- Command ran with cwd /Users/davec/.hermes/hermes-agent and exit code 0.

## Concepts
- kanban board configuration
- profile roster
- auto-decompose
- assignee eligibility
- config defaults

## Files
- `/Users/davec/.hermes/kanban/boards/default/board.json`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_decompose.py`

_Importance: 4 · Confidence: 1_
