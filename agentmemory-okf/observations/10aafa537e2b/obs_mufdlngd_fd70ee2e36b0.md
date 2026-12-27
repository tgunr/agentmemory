---
type: FileRead
title: Read gateway inbound message event schemas
description: First 160 lines of gateway platform event module show shared enums and MessageEvent fields
resource: agentmemory://observation/obs_mufdlngd_fd70ee2e36b0
tags: ["gateway platform adapters", "MessageEvent dataclass", "MessageType enum", "ProcessingOutcome enum", "reply anchoring", "delivery ledger", "queued /queue chain", "media text inlining", "fileread"]
timestamp: 2026-09-24T10:15:18.006866+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

A file read returned the first 160 lines of the gateway event module, covering shared enums and the MessageEvent dataclass. These schemas are central to adapter normalization and message processing behavior, so the details help trace reply anchoring, ledgering, media handling, and prompt responses.

## Facts
- File: /Users/davec/.hermes/hermes-agent/gateway/platforms/event.py, read with limit 160 and offset 1.
- event.py is a leaf module defining inbound message event types shared by every gateway platform adapter and must not import from gateway.platforms.*.
- It defines MessageType enum with TEXT, LOCATION, PHOTO, VIDEO, AUDIO, VOICE, DOCUMENT, STICKER, and COMMAND, plus ProcessingOutcome enum with SUCCESS, FAILURE, and CANCELLED for message-processing lifecycle hooks.
- MessageEvent is a dataclass normalized shape produced by adapters, with text, message_type defaulting to TEXT, optional user_id/user_name for per-message prompt builders, source SessionSource, raw_message, message_id, media attachment fields, reply-to fields, and prompt_response.
- media_urls are local file paths for vision tool access, paired with media_types and media_text_inlined; media_text_inlined is a per-attachment text-inlining contract where None means legacy text/* already inlined into text.
- ledger_message_id is the delivery-ledger identity for the final send when it differs from message_id; a queued /queue chain answers the LAST message of the chain so its final send is ledgered under that message id, avoiding collision and overwrite when keyed on the opening event id.
- reply_anchor_override is the reply anchor for the final send when answering a different message than the one that opened the turn, such as after a successful busy redirect; _reply_anchor_for_event honours it over message_id, and None means derive normally; reference #115001.
- platform_update_id stores a Telegram update_id so /restart can advance the new gateway past it even if PTB shutdown ACK times out.
- prompt_response is structured interactive prompt reply data, {prompt_id, option_id, label?, prompt_message_id?}, routed to approval/slash-confirm/clarify resolvers before dispatch.
- Comments note source is Optional and typed None but production always sets it; typing it Optional exposes about 60 unguarded .source attribute reads and is a separate change.
- The displayed output was truncated after line 76 around auto-loaded skills for topic/channel bindings, so later fields are not captured.

## Concepts
- gateway platform adapters
- MessageEvent dataclass
- MessageType enum
- ProcessingOutcome enum
- reply anchoring
- delivery ledger
- queued /queue chain
- media text inlining
- interactive prompt response
- Telegram update_id

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/platforms/event.py`

_Importance: 2 · Confidence: 1_
