---
type: Search
title: Search for agent state and context management patterns
description: Scanning python files for state management and session release logic
resource: agentmemory://observation/obs_mv2ithvq_f23aea158302
tags: ["agent state management", "session lease", "app_context", "state cleanup", "gateway lifecycle", "search"]
timestamp: 2026-10-10T15:00:04.128577+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 7
confidence: 1
---
# Summary

I searched the codebase for patterns related to agent state, session management, and app context to understand how the agent's lifecycle and state are controlled. The results reveal a robust mechanism for releasing agent states and managing session leases within the gateway and platform adapters.

## Facts
- The pattern search identified several key methods related to agent state management: `_release_running_agent_state` and `_reset_per_turn_agent_state`.
- `_release_running_agent_state` is used extensively across gateway components (`run_turn.py`, `run_startup.py`, `run_agent_cache.py`, `run_inbound.py`, `run_shutdown.py`, `slash_commands_session.py`) to manage session leases and agent state.
- Slack-specific context handling involves `app_context_changed` events and `app_context` extraction in `adapter.py`.
- State management is a critical part of the gateway lifecycle, including startup, turn execution, and shutdown.

## Concepts
- agent state management
- session lease
- app_context
- state cleanup
- gateway lifecycle

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run_agent_cache.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_context.py`
- `/Users/davec/.hermes/hermes-agent/plugins/platforms/slack/adapter.py`

_Importance: 7 · Confidence: 1_
