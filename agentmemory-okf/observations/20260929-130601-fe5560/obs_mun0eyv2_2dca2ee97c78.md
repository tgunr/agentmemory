---
type: CommandRun
title: Extracted StreamDeltaPayload and MessageCompletePayload event contracts
description: Grep of tui_gateway/contracts/events.py for message event payload classes
resource: agentmemory://observation/obs_mun0eyv2_2dca2ee97c78
tags: ["event payload contracts", "message.delta / message.complete wire events", "Pydantic payload models", "commandrun"]
timestamp: 2026-09-29T18:28:20.603808+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Ran a grep via subprocess to extract the StreamDeltaPayload and MessageCompletePayload class definitions and their registered wire events from the Hermes agent TUI gateway contracts file. The output reveals the schema for streaming message deltas (text/rendered/verbose) and terminal message completion payloads (including usage, status, error, billing, and persistence fields), which define the message event contract between server and client.

## Facts
- StreamDeltaPayload (line 110) has fields: text (str), rendered (str | None), verbose (bool | None)
- MessageCompletePayload (line 183) has fields: text, usage, status (TurnStatus), reasoning, warning, response_previewed, response_transformed, billing, failure_reason, rendered, error, recoverable, error_surface, partial, persisted_turn
- StreamDeltaPayload is bound to events: message.delta, reasoning.delta, reasoning.available, thinking.delta
- MessageCompletePayload is bound to event: message.complete
- Source file: /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py
- Grep produced a SyntaxWarning about invalid escape sequence \"|\" in the pattern string

## Concepts
- event payload contracts
- message.delta / message.complete wire events
- Pydantic payload models

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`

_Importance: 5 · Confidence: 1_
