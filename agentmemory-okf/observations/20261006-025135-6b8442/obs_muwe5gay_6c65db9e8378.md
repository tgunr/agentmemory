---
type: discovery
title: Investigate home_override and Kanban worker context
description: Searching for the origin of home_override and Kanban environment variables
resource: agentmemory://observation/obs_muwe5gay_6c65db9e8378
tags: ["context variable override", "Kanban task environment", "profile home pinning", "hermes_constants", "discovery"]
timestamp: 2026-10-06T08:02:46.854117+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

The user performed a grep search to trace how the agent handles directory overrides and Kanban workspace context. The results reveal that home_override is a mechanism to ensure correct profile paths in multi-threaded environments and that Kanban tasks rely on specific environment variables defined in the prompt builder and constants.

## Facts
- home_override is used in load_soul_md to pin the profile home when ContextVar reads fail.
- Kanban workers utilize $HERMES_KANBAN_TASK and $HERMES_KANBAN_WORKSPACE environment variables.
- get_hermes_home_override() is used in pm/environments.py to set the environment base.
- hermes_constants.py manages set_hermes_home_override, reset_hermes_home_override, and get_hermes_home_override.

## Concepts
- context variable override
- Kanban task environment
- profile home pinning
- hermes_constants

## Files
- `/Users/davec/.hermes/hermes-agent/agent/prompt_builder.py`
- `/Users/davec/.hermes/hermes-agent/pm/environments.py`
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 5 · Confidence: 1_
