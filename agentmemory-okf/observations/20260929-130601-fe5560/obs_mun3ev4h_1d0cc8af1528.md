---
type: CommandRun
title: Grep search for message payload classes and stream handling
description: Searched events.py for MessageStartPayload/MessageDeltaPayload and use-message-stream for message.start/delta/complete handling
resource: agentmemory://observation/obs_mun3ev4h_1d0cc8af1528
tags: ["MessageStartPayload", "MessageDeltaPayload", "use-message-stream", "message.start/delta/complete", "phase running/complete", "commandrun"]
timestamp: 2026-09-29T19:52:14.604401+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Executed a Python subprocess script to grep for message payload class definitions and stream event handling. The MessageStartPayload/MessageDeltaPayload classes were not found in events.py via grep, suggesting they may be named differently or located elsewhere. The use-message-stream hook contains running/complete phase logic with delegate.complete/delegate.running handling and comments about sealing turns and resuming onto running sessions.

## Facts
- Grep for class MessageStartPayload and MessageDeltaPayload in /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py returned no matches
- In /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-message-stream/index.ts, line 491 shows phase: 'running' | 'complete', line 519 shows phase === 'complete' ? 'delegate.complete' : 'delegate.running'
- Lines 535, 637, 870, 891, 893 in use-message-stream/index.ts contain comments about running phase, dedupe, sealing, and adopted turns hydrating onto running sessions
- SyntaxWarning: invalid escape sequence "|" used in regex pattern for grep command

## Concepts
- MessageStartPayload
- MessageDeltaPayload
- use-message-stream
- message.start/delta/complete
- phase running/complete

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-message-stream/index.ts`

_Importance: 4 · Confidence: 1_
