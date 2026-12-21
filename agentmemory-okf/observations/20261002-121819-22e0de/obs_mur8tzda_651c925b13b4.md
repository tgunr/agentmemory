---
type: Search
title: Discovered max_turns configuration defaults
description: Searched hermes-cli codebase for max_turns and DEFAULT_MAX_TURNS defaults
resource: agentmemory://observation/obs_mur8tzda_651c925b13b4
tags: ["configuration defaults", "agent max_turns", "DEFAULT_MAX_TURNS", "search"]
timestamp: 2026-10-02T17:35:02.729460+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 2
confidence: 1
---
# Summary

A terminal grep was run to locate max_turns configuration defaults in the hermes-agent codebase. It found two locations in config_defaults.py (one schema entry defaulting to None, one config entry defaulting to 20) and a module-level DEFAULT_MAX_TURNS constant of 20 in goals.py, establishing 20 as the operative default max turns value.

## Facts
- hermes_cli/config_defaults.py line 78: "max_turns": None (schema DEFAULT_CONFIG)
- hermes_cli/config_defaults.py line 1407: "max_turns": 20
- hermes_cli/goals.py line 32: DEFAULT_MAX_TURNS = 20

## Concepts
- configuration defaults
- agent max_turns
- DEFAULT_MAX_TURNS

## Files
- `hermes_cli/config_defaults.py`
- `hermes_cli/goals.py`

_Importance: 2 · Confidence: 1_
