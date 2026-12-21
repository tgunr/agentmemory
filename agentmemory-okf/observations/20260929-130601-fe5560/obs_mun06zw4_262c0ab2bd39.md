---
type: Search
title: Searched for message lifecycle definitions and usages
description: Ran grep queries across gateway and desktop app directories
resource: agentmemory://observation/obs_mun06zw4_262c0ab2bd39
tags: ["message lifecycle", "message.complete", "message.start", "TypeScript type definitions", "search"]
timestamp: 2026-09-29T18:22:08.688122+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Executed three grep commands to locate message lifecycle function definitions and usages. The first search found no Python function definitions in gateway directories. The second found extensive documentation of message.start → message.complete in types.ts. The third identified many desktop app files referencing message.complete, indicating a well-established message completion pattern across the codebase.

## Facts
- No matches found for `def _emit` or `def render_message` in /Users/davec/.hermes/hermes-agent/tui_gateway/ or /Users/davec/.hermes/hermes-agent/gateway/
- types.ts line 58 documents whole-turn wall-clock seconds as message.start → message.complete
- types.ts lines 104, 216, 219, 223, 225, 228, 231 reference message.complete with various statuses including "error"
- 24+ files in apps/desktop/src/ contain `message.complete`, including types.ts, use-composer-queue.ts, use-statusbar-items.tsx, multiple test files, and use-message-stream hook files

## Concepts
- message lifecycle
- message.complete
- message.start
- TypeScript type definitions

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/chat-messages/types.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/composer/hooks/use-composer-queue.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-message-stream/utils.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-message-stream/interrupted-reply.ts`

_Importance: 5 · Confidence: 1_
