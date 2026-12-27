---
type: Observation
title: Inspect TUI gateway event contracts and TurnStatus location
description: Code exploration of tui_gateway/contracts/events.py to map message payloads
resource: agentmemory://observation/obs_mun32zww_c1365a0a6ebc
tags: ["WebSocket event contract", "TUI gateway", "Python dataclass payload schemas", "streaming message deltas", "TurnStatus enum", "observation"]
timestamp: 2026-09-29T19:43:00.939795+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The agent inspected the TUI gateway's event contract definitions to understand how turn stream messages and payloads are structured, and located the TurnStatus enum/class definition. This establishes the wire format for gateway events relevant to session streaming and status updates.

## Facts
- events.py lines 55-137 define gateway contract payloads: gateway.ready (skin, change_events, replay_epoch, heartbeat), skin.changed, SetupReadyPayload (provider_configured, inference_provider, free_tier, has_identity, other_providers, error, optional error_code/retryable/retry_after/finished_at), ErrorPayload (single message field), NoticePayload (message), message.start (no payload), StreamDeltaPayload (text, optional rendered, optional verbose), reasoning.delta/reasoning.available/thinking.delta, MessageInterimPayload (text, already_streamed), message.interim.
- TurnStatus class is defined at /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py:137 (grep for 'class TurnStatus' returned no hits in contracts/types.py or contracts/common.py).
- The file uses a decorator-based event registry with event(name, payload_class, doc=...) and payload classes deriving from a base Payload/OpenPayload; StreamDeltaPayload is shared by message.delta, reasoning.delta, reasoning.available, and thinking.delta.
- Execution completed successfully via subprocess sed/grep (exit_code 0, 3192 bytes captured, no truncation).

## Concepts
- WebSocket event contract
- TUI gateway
- Python dataclass payload schemas
- streaming message deltas
- TurnStatus enum

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`

_Importance: 4 · Confidence: 1_
