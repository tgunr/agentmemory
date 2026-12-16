---
type: discovery
title: Created agentmemory-hermes-bridge skill
description: New knowledge bridge for Hermes Agent and agentmemory integration
resource: agentmemory://observation/obs_mrylh6rw_b63edb91f56f
tags: ["agentmemory actions", "Hermes /todo", "plugin hooks", "quick-command pattern", "REST API integration", "discovery"]
timestamp: 2026-07-24T07:04:17.016810+00:00
source: agentmemory
session_id: 20260723_164525_968008
importance: 7
confidence: 1
---
# Summary

A new skill 'agentmemory-hermes-bridge' was created to document the integration between Hermes Agent and the agentmemory system. It provides critical distinctions between session-local todos and durable actions, along with REST API contracts and plugin hook details.

## Facts
- Hermes /todo is session-local; agentmemory actions are durable and structured.
- agentmemory actions use lifecycle states: pending, active, done, blocked, cancelled.
- REST endpoints for actions are located in src/triggers/api.ts.
- Hermes quick-commands are configured in ~/.hermes/config.yaml.
- Integration requires AGENTMEMORY_SECRET for Bearer authentication.
- Plugin hooks include system_prompt_block, prefetch, sync_turn, and on_session_end.

## Concepts
- agentmemory actions
- Hermes /todo
- plugin hooks
- quick-command pattern
- REST API integration

## Files
- `src/types.ts`
- `src/functions/actions.ts`
- `src/triggers/api.ts`
- `integrations/hermes/__init__.py`
- `~/.hermes/config.yaml`

_Importance: 7 · Confidence: 1_
