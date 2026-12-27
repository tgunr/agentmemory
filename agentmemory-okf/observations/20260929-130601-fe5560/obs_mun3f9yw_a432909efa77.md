---
type: CommandRun
title: Inspected message stream events in events.py
description: Sed range 88-126 and grep for message.* event names
resource: agentmemory://observation/obs_mun3f9yw_a432909efa77
tags: ["TUI gateway event contract", "message stream events", "StreamDeltaPayload", "commandrun"]
timestamp: 2026-09-29T19:52:33.844199+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Inspected the events.py contract file to catalog all message-related stream events and their payloads. The file defines five message lifecycle events (start, delta, interim, complete, reaction) plus several related reasoning/thinking events that share StreamDeltaPayload. This establishes the event schema used by the TUI gateway for turn streaming.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py
- Line 107: event("message.start", None, doc="A turn began streaming; no payload.")
- Line 120: event("message.delta", StreamDeltaPayload, doc="One streamed chunk of the assistant reply.")
- Line 133: event("message.interim", MessageInterimPayload, ...)
- Line 205: event("message.complete", MessageCompletePayload, doc="The turn ended: final text, usage and outcome.")
- Line 575: event("message.reaction", MessageReactionPayload, doc="The agent reacted to a message; paint it live.")
- StreamDeltaPayload fields: text (str), rendered (str | None), verbose (bool | None)
- StreamDeltaPayload is shared by message.delta, reasoning.delta, reasoning.available, and thinking.delta events

## Concepts
- TUI gateway event contract
- message stream events
- StreamDeltaPayload

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`

_Importance: 5 · Confidence: 1_
