---
type: FileRead
title: Read agent init fallback module
description: /home/davec/.hermes/hermes-agent/agent/agent_init_fallback.py
resource: agentmemory://observation/obs_mxudmg7x_04a9c32d672e
tags: ["fallback chain initialization", "provider failover", "agent runtime helpers", "fileread"]
timestamp: 2026-12-19T12:11:34.941364+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 3
confidence: 1
---
# Summary

The agent read a Python module that implements init-time fallback chain logic: normalizing legacy single-dict or list fallback model configs, setting up ordered backup providers, and walking the chain to route the agent to the first rung whose credentials resolve. This reveals the provider failover architecture used when the primary model cannot build its client.

## Facts
- Tool: read_file, path: /home/davec/.hermes/hermes-agent/agent/agent_init_fallback.py
- Status: ok, duration_ms: 398, no error
- Module defines _fallback_entries(), _init_fallback_chain(), walk_init_fallback_chain()
- Class InitFallbackPick (frozen dataclass) holds client, bound, refused, index fields
- Uses agent.agent_runtime_helpers.sync_credential_pool_entry_id for pool-entry identity
- Imports from hermes_cli.fallback_config: resolve_entry_api_key, pre_agent_fallback_notice
- Imports from agent.auxiliary_client: resolve_provider_client

## Concepts
- fallback chain initialization
- provider failover
- agent runtime helpers

## Files
- `/home/davec/.hermes/hermes-agent/agent/agent_init_fallback.py`

_Importance: 3 · Confidence: 1_
