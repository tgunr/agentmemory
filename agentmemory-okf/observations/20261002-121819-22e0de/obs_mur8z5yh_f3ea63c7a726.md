---
type: Search
title: Search for max_turns usage
description: Identifying all references to the max_turns configuration parameter
resource: agentmemory://observation/obs_mur8z5yh_f3ea63c7a726
tags: ["configuration migration", "nested configuration", "default values", "search"]
timestamp: 2026-10-02T17:39:04.548085+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 5
confidence: 1
---
# Summary

The user performed a grep search to identify where the 'max_turns' parameter is read or manipulated across the codebase. This reveals a pattern of migrating 'max_turns' from the root configuration into an 'agent' sub-dictionary.

## Facts
- max_turns is used in config.py for migrating/syncing between root-level and agent-level config
- goals.py uses max_turns from data via int(data.get("max_turns") or DEFAULT_MAX_TURNS)
- cli_status_bar_mixin.py accesses max_turns from goal_state
- setup.py and setup_quick.py set default max_turns values (90 and 150)

## Concepts
- configuration migration
- nested configuration
- default values

## Files
- `hermes_cli/config.py`
- `hermes_cli/goals.py`
- `hermes_cli/setup.py`
- `hermes_cli/cli_status_bar_mixin.py`
- `hermes_cli/setup_quick.py`

_Importance: 5 · Confidence: 1_
