---
type: CommandRun
title: Examine plugin enablement logic
description: Analyzing pm/plugins_state.py to understand plugin filtering
resource: agentmemory://observation/obs_muurxfwg_7b5990e7feaf
tags: ["plugin management", "configuration parsing", "order-preserving list", "plugin enablement logic", "commandrun"]
timestamp: 2026-10-05T04:52:55.355758+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

The user ran a grep command to inspect how plugins are gated/enabled in the system. This reveals the logic for merging enabled and disabled plugin lists from configuration files.

## Facts
- Plugin enablement is determined by comparing "enabled" and "disabled" lists in the configuration.
- The logic in _enabled_from_config implements order-preserving enablement.
- A plugin is considered enabled if it is in the "enabled" list AND not in the "disabled" set.
- The filtering also checks the base name of the path (rsplit by /) against the disabled list.

## Concepts
- plugin management
- configuration parsing
- order-preserving list
- plugin enablement logic

## Files
- `pm/plugins_state.py`

_Importance: 5 · Confidence: 1_
