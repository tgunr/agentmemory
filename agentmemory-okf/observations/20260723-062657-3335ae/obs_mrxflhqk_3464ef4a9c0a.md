---
type: FileRead
title: Read gateway-event.ts message stream handler
description: use-message-stream hook file in desktop app
resource: agentmemory://observation/obs_mrxflhqk_3464ef4a9c0a
tags: ["React custom hook", "gateway event dispatch", "Zustand store integration", "TypeScript dependency injection via deps object", "fileread"]
timestamp: 2026-07-23T11:31:53.972596+00:00
source: agentmemory
session_id: 20260723_062657_3335ae
importance: 4
confidence: 1
---
# Summary

Read the gateway-event.ts file which contains the useGatewayEventHandler hook. This file dispatches gateway events for the message stream, handling assistant text/reasoning deltas, tool calls, session state patches, terminal chunks, notifications, and haptics. It was extracted from the larger useMessageStream hook and depends on a rich set of store actions and callbacks passed via GatewayEventDeps.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-message-stream/gateway-event.ts
- Exports useGatewayEventHandler(deps: GatewayEventDeps), extracted from useMessageStream
- GatewayEventDeps interface includes refs for activeSessionId, compactedTurn, nativeSubagentSessions, and callbacks for assistant deltas, tool calls, session state updates, and haptics
- Imports span @tanstack/react-query, React, stores (session, clarify, compaction, gateway, notifications, pet, prompts, subagents, todos, tool-diffs, updates, workspace-events), libs (chat-messages, chat-runtime, completion-sound, gateway-events, haptics, provider-setup-errors), and terminal modules
- Uses types RpcEvent from @types/hermes and ClientSessionState from local types

## Concepts
- React custom hook
- gateway event dispatch
- Zustand store integration
- TypeScript dependency injection via deps object

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-message-stream/gateway-event.ts`

_Importance: 4 · Confidence: 1_
