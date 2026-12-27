---
type: CommandRun
title: Search Hermes desktop chat runtime for optimistic user append and event payloads
description: Inspecting contracts/events.py and apps/desktop/src/lib/chat-runtime.ts to understand message streaming and optimistic UI behavior
resource: agentmemory://observation/obs_mun28yd2_638bcb2db511
tags: ["optimistic UI", "MessageStartPayload", "MessageDeltaPayload", "prompt.submit", "chat-runtime.ts", "Hermes agent desktop app", "commandrun"]
timestamp: 2026-09-29T19:19:39.246859+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

A code execution searched the Hermes agent repository for message event payload classes and desktop optimistic user-message handling. The contract payload class grep found nothing, while the desktop chat runtime confirmed optimistic attachment and bubble logic tied to issue #63682. The results point to use-prompt-actions as the submit path in the desktop app.

## Facts
- grep for class MessageStartPayload and class MessageDeltaPayload in /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py returned no matches, so those class names are not defined there.
- /Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/chat-runtime.ts line 219 documents a display ref for the optimistic in-flight user bubble.
- chat-runtime.ts lines 225-239 discuss optimisticAttachmentRef and blob: previews from OS drops bypassing data-URL, with a reference to rendering inline in the optimistic bubble (#63682).
- chat-runtime.ts line 371 references reasoning about the optimistic/streaming message age.
- Multiple desktop files reference prompt.submit, including use-prompt-actions/submit.ts, use-prompt-actions/index.ts, use-prompt-actions/utils.ts, use-prompt-actions/slash.ts, and use-prompt-actions/rewind.ts.
- Other prompt.submit matches include app/chat/index.tsx, transcript-backfill.ts, session-rpc-dispatcher.ts, use-session-tile-delegate.ts, and quick-entry/quick-entry-app.tsx.

## Concepts
- optimistic UI
- MessageStartPayload
- MessageDeltaPayload
- prompt.submit
- chat-runtime.ts
- Hermes agent desktop app

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/chat-runtime.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/submit.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/index.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/utils.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/rewind.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/index.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 3 · Confidence: 1_
