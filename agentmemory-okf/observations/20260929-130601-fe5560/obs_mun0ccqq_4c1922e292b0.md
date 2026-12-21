---
type: Search
title: Searched message event definitions and message.complete references
description: Explored Hermes TUI gateway event system in contracts/events.py and prompt_turn.py
resource: agentmemory://observation/obs_mun0ccqq_4c1922e292b0
tags: ["message event system", "message.complete", "turn lifecycle", "search"]
timestamp: 2026-09-29T18:26:18.620421+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

The agent ran grep searches to understand the message event lifecycle in the Hermes TUI gateway. It found message.complete defined in contracts/events.py as the terminal turn event, and identified its emission site and downstream handling in prompt_turn.py, where state mutation occurs after message.complete is published.

## Facts
- contracts/events.py defines message events: message.start (line 107), message.delta (line 120), message.interim (line 133), message.complete (line 205), message.reaction (line 575)
- message.complete docstring: "The turn ended: final text, usage and outcome." (events.py line 205)
- prompt_turn.py references message.complete at lines 681, 704, 741, 858, 1109, 1113
- message.complete is emitted at prompt_turn.py line 1109 via _emit("message.complete", sid, payload)
- prompt_turn.py line 1113 notes goal judge + loop tick evaluation mutate persisted state AFTER message.complete

## Concepts
- message event system
- message.complete
- turn lifecycle

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 3 · Confidence: 1_
