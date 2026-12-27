---
type: discovery
title: Desktop submit and hidden display_kind handling exploration
description: Located submit.ts and surveyed optimistic bubble and display_kind='hidden' handling
resource: agentmemory://observation/obs_mun33eiv_4d32e33cc62b
tags: ["optimistic user bubble", "display_kind hidden", "chat runtime", "discovery"]
timestamp: 2026-09-29T19:43:19.875164+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Explored desktop codebase to locate prompt submission entrypoint and how hidden display_kind messages are filtered. Found submit.ts under use-prompt-actions, optimistic user bubble handling in chat-runtime.ts, and confirmed toChatMessages drops hidden codex sidecar messages.

## Facts
- submit.ts is at apps/desktop/src/app/session/hooks/use-prompt-actions/submit.ts
- prompt.submit referenced in chat/index.tsx, session-tile-actions.ts, transcript-backfill.ts, onboarding-handoff.ts, handoff-leg.ts and tests
- chat-runtime.ts has optimistic (in-flight) user bubble display ref near line 219
- toChatMessages returns [] for messages with display_kind='hidden' that carry codex_message_items
- display_kind variants seen: hidden, model_switch, async_delegation_complete

## Concepts
- optimistic user bubble
- display_kind hidden
- chat runtime

## Files
- `apps/desktop/src/app/session/hooks/use-prompt-actions/submit.ts`
- `apps/desktop/src/lib/chat-runtime.ts`

_Importance: 4 · Confidence: 1_
