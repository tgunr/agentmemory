---
type: CommandRun
title: Inspect config defaults and grep for fallback usage
description: Looked at delegation config and fallback references across codebase
resource: agentmemory://observation/obs_mxudicx4_79da36b51d00
tags: ["fallback providers", "delegation config", "auxiliary model fallback", "commandrun"]
timestamp: 2026-12-19T12:08:24.040073+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 4
confidence: 1
---
# Summary

Inspected the delegation config defaults and searched the codebase for fallback-related code. The top-level delegation config supports a fallback_providers chain with inheritance semantics for unpinned children, and several agent modules reference fallback behavior for image-to-text, auxiliary models, and chat completion.

## Facts
- hermes_cli/config_defaults.py delegation section defines fallback_providers (None = inherit parent chain for unpinned children; [] = disable)
- Delegated children pinned by provider/endpoint/model get no fallback unless explicitly declared
- agent/agent_init.py caches image-to-text fallbacks per payload/URL
- agent/context_compressor_telemetry.py classifies failures as aux_model_fallback
- Fallback references also in agent/auxiliary_hooks.py, agent/conversation_loop.py, agent/chat_completion_helpers.py

## Concepts
- fallback providers
- delegation config
- auxiliary model fallback

## Files
- `hermes_cli/config_defaults.py`
- `agent/agent_init.py`
- `agent/context_compressor_telemetry.py`
- `agent/auxiliary_hooks.py`
- `agent/conversation_loop.py`
- `agent/chat_completion_helpers.py`

_Importance: 4 · Confidence: 1_
