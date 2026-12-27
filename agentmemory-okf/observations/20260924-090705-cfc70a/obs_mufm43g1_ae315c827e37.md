---
type: FileRead
title: read gateway/run_inbound.py inbound message pipeline
description: ~/.hermes/hermes-agent/gateway/run_inbound.py
resource: agentmemory://observation/obs_mufm43g1_ae315c827e37
tags: ["inbound message pipeline", "Mixin pattern", "Discord message handling", "plugin hook system", "import cycle avoidance", "fileread"]
timestamp: 2026-09-24T14:13:35.467384+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 2
confidence: 1
---
# Summary

Read the inbound message pipeline module run_inbound.py which contains GatewayInboundMixin handling Discord/Telegram-style message events, including triggering note stripping, plugin pre-dispatch hooks, and session/auth preparation. This is part of the GatewayRunner architecture where run.py internals were split into mixin modules.

## Facts
- File defines GatewayInboundMixin for GatewayRunner's inbound message pipeline (_handle_message, text/media preparation, durable-turn markers, plugin injection)
- Split out of gateway/run.py; bound onto GatewayRunner via MRO
- discord_triggering_note() builds a model-facing routing note for Discord turns; strip_discord_triggering_note() removes it from durable user rows
- GatewayInboundMixin._hm_pre_gateway_dispatch_hook runs pre_gateway_dispatch plugin hook before auth; results can skip, rewrite, or allow dispatch
- Imports from gateway.run_common, gateway.run_inbound_unauthorized, gateway.session, gateway.turn_lease, gateway.config, gateway.platforms.base, gateway.platforms.event
- gateway.run internals are imported lazily inside method bodies to avoid import cycles

## Concepts
- inbound message pipeline
- Mixin pattern
- Discord message handling
- plugin hook system
- import cycle avoidance

## Files
- `~/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 2 · Confidence: 1_
