---
type: FileRead
title: Read gateway/run_inbound.py inbound pipeline helpers
description: Lines 15-74 of 2143-line inbound message pipeline module
resource: agentmemory://observation/obs_mufdmj1b_8e0d82b823fa
tags: ["Discord triggering note", "pre_gateway_dispatch plugin hook", "inbound message pipeline", "fileread"]
timestamp: 2026-09-24T10:15:58.937413+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

Inspected the top section of the inbound message pipeline module. It establishes imports and two Discord-specific helpers that manage a triggering-message routing note, plus the mixin class beginning with a pre-dispatch plugin hook that can skip or rewrite events before authorization.

## Facts
- Module imports json, os, re, time, suppress, Platform, EphemeralReply, MessageEvent/MessageType, _UNSET, pairing helpers, session helpers, TurnLeaseTimeoutError
- Defines discord_triggering_note(message_id) returning model-facing routing note string for Discord turns
- Defines strip_discord_triggering_note(event, message_text) which removes the prepended Discord triggering note from persisted authored text
- Defines GatewayInboundMixin with _hm_pre_gateway_dispatch_hook running pre_gateway_dispatch plugin hook before auth

## Concepts
- Discord triggering note
- pre_gateway_dispatch plugin hook
- inbound message pipeline

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 2 · Confidence: 1_
