---
type: FileRead
title: Read gateway/run_inbound.py inbound message pipeline
description: Top portion of the file defining GatewayInboundMixin
resource: agentmemory://observation/obs_mufly0m8_2783d126a8b3
tags: ["inbound message pipeline", "plugin hooks", "import cycle", "mixin pattern", "Discord triggering note", "fileread"]
timestamp: 2026-09-24T14:08:51.862750+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 4
confidence: 1
---
# Summary

Read the top portion of gateway/run_inbound.py, which defines GatewayInboundMixin handling inbound messages, media preparation, durable-turn markers, and plugin injection. The module was split from gateway/run.py and uses lazy imports to avoid circular imports while keeping patch targets interceptable at call time.

## Facts
- Defines GatewayInboundMixin: inbound message pipeline (_handle_message, text/media preparation, durable-turn markers, plugin injection) for GatewayRunner
- Split out of gateway/run.py; bound onto GatewayRunner via MRO
- gateway.run internals imported lazily inside method bodies to avoid import cycle; patch("gateway.run.X") still intercepts at call time
- Logger named "gateway.run" for parity with origin module
- Contains discord_triggering_note() and strip_discord_triggering_note() helpers for Discord turn context notes
- _hm_pre_gateway_dispatch_hook runs pre_gateway_dispatch plugin hook before auth; None or {"action":"skip"} drops the event

## Concepts
- inbound message pipeline
- plugin hooks
- import cycle
- mixin pattern
- Discord triggering note

## Files
- `gateway/run_inbound.py`

_Importance: 4 · Confidence: 1_
