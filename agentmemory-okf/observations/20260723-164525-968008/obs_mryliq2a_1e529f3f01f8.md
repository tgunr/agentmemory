---
type: discovery
title: Hermes agentmemory bridge skill viewed
description: skill_view for agentmemory-hermes-bridge
resource: agentmemory://observation/obs_mryliq2a_1e529f3f01f8
tags: ["Hermes agentmemory bridge", "/todo vs agentmemory actions distinction", "quick commands configuration", "REST API authentication", "plugin hooks", "discovery"]
timestamp: 2026-07-24T07:05:28.682208+00:00
source: agentmemory
session_id: 20260723_164525_968008
importance: 6
confidence: 1
---
# Summary

The agentmemory-hermes-bridge skill was viewed, revealing documentation for bridging Hermes Agent and agentmemory. It clarifies that Hermes /todo is session-local while agentmemory actions are durable with full lifecycle and REST surface. The skill provides code references, quick-command wiring patterns, REST call contracts, and plugin hook details.

## Facts
- Hermes /todo is session-local and not part of agentmemory's storage schema
- agentmemory actions have lifecycle states: pending, active, done, blocked, cancelled
- Action schema defined at src/types.ts:649; CRUD in src/functions/actions.ts
- REST endpoints for actions at src/triggers/api.ts:2316 including POST /agentmemory/actions and GET /agentmemory/actions
- Quick commands configured in ~/.hermes/config.yaml under quick_commands with type: exec
- Client auth uses AGENTMEMORY_SECRET env var with Authorization: Bearer header
- Hermes plugin hooks include system_prompt_block, prefetch, sync_turn, on_session_end, on_pre_compress, on_memory_write
- Hook scripts must not import iii-sdk; they should call agentmemory HTTP API directly

## Concepts
- Hermes agentmemory bridge
- /todo vs agentmemory actions distinction
- quick commands configuration
- REST API authentication
- plugin hooks

## Files
- `src/types.ts`
- `src/functions/actions.ts`
- `src/triggers/api.ts`
- `integrations/hermes/__init__.py`
- `~/.hermes/config.yaml`
- `references/hermes-quick-commands.md`
- `references/hermes-plugin.md`

_Importance: 6 · Confidence: 1_
