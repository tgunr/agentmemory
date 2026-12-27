---
type: FileRead
title: Read events.py contract definitions (lines 100-169)
description: tui_gateway contracts event payloads and turn stream events
resource: agentmemory://observation/obs_mun176n7_7227cafe8c75
tags: ["event contract definitions", "turn stream events", "payload classes", "WireEnum", "fileread"]
timestamp: 2026-09-29T18:50:17.057544+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Read the middle portion of the events.py contract file, revealing the turn stream event definitions including StreamDeltaPayload, MessageInterimPayload, TurnStatus enum, ErrorSurface, and BillingBlock classes. The file is 731 lines total and was truncated at line 169, requiring offset=170 to continue reading the remaining event contracts.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py, 731 total lines, 26468 bytes
- Read offset 100, limit 70; truncated, continues at offset 170
- event("notice", NoticePayload) — informational one-liner for session capabilities refreshed
- Turn stream section defines: message.start, message.delta, reasoning.delta, reasoning.available, thinking.delta, message.interim
- StreamDeltaPayload fields: text (str), rendered (str|None), verbose (bool|None)
- MessageInterimPayload fields: text (str), already_streamed (bool)
- TurnStatus WireEnum: complete, error, interrupted
- ErrorSurface fields: layer, code, retryable, provider, model, resets_at; model_config allows extra
- BillingBlock fields: provider, provider_label, model, billing_url, is_nous, message, unverified

## Concepts
- event contract definitions
- turn stream events
- payload classes
- WireEnum

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`

_Importance: 4 · Confidence: 1_
