---
type: FileRead
title: Inspect _build_roster implementation
description: Analyzing kanban_decompose.py for profile and routing logic
resource: agentmemory://observation/obs_mupvjvv6_6856f53e0494
tags: ["task routing", "profile management", "kanban decomposition", "fileread"]
timestamp: 2026-10-01T18:35:30.447256+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

The user searched for the implementation of _build_roster in hermes_cli/kanban_decompose.py. This reveals how the agent identifies available profiles for task routing and handles cases where profiles might be missing descriptions.

## Facts
- _build_roster() uses profiles_mod.list_profiles() to generate a list of dicts and a set of valid names.
- Roster entries contain name, description, and a boolean has_description.
- _format_roster() handles empty rosters by returning a warning string indicating the decomposer cannot route work.
- _Routing object is initialized using the roster and valid_names from _build_roster().

## Concepts
- task routing
- profile management
- kanban decomposition

## Files
- `~/.hermes/hermes-agent/hermes_cli/kanban_decompose.py`

_Importance: 4 · Confidence: 1_
