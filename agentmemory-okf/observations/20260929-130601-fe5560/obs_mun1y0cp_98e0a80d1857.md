---
type: Search
title: Search for TurnStatus and message payload contracts in events.py
description: Inspecting tui_gateway/contracts/events.py for TurnStatus and message payload classes
resource: agentmemory://observation/obs_mun1y0cp_98e0a80d1857
tags: ["TurnStatus", "WireEnum", "event contracts", "message payload", "search"]
timestamp: 2026-09-29T19:11:08.612661+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

A search was run against the contracts events module to locate TurnStatus and any MessageDeltaPayload/MessageStartPayload classes. TurnStatus exists as a WireEnum at line 137 and is used in a status field and exported, but no MessageDeltaPayload or MessageStartPayload classes were found, suggesting they may be named differently or live elsewhere.

## Facts
- TurnStatus defined at /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py:137 as a WireEnum subclass
- TurnStatus referenced at events.py:190 (status: TurnStatus | None = None) and events.py:729 (exported in __all__)
- No matches found for MessageDeltaPayload or MessageStartPayload in events.py
- grep produced a SyntaxWarning about invalid escape sequence "\|" in the Python string

## Concepts
- TurnStatus
- WireEnum
- event contracts
- message payload

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`

_Importance: 3 · Confidence: 1_
