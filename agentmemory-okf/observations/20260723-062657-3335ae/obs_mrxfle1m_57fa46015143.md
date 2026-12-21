---
type: Search
title: Session state update functions usage across codebase
description: Search results for updateSessionState and syncSessionStateToView patterns
resource: agentmemory://observation/obs_mrxfle1m_57fa46015143
tags: ["Session state management", "updateSessionState", "syncSessionStateToView", "search"]
timestamp: 2026-07-23T11:31:49.206987+00:00
source: agentmemory
session_id: 20260723_062657_3335ae
importance: 4
confidence: 1
---
# Summary

A codebase search revealed extensive usage of session state management functions across 8 files in the session hooks directory. The updateSessionState function is used in message streaming, prompt actions, and session action implementations, while syncSessionStateToView is used to synchronize state between runtime and view layers. This indicates a distributed session state architecture where state updates are triggered from multiple entry points and synchronized to UI views.

## Facts
- Search pattern matched updateSessionState, updateSessionState with parentheses/comma, and syncSessionStateToView
- Total count of matches: 50
- Matches found across 8 files in src/app/session/hooks/
- updateSessionState appears in implementation files: use-prompt-actions/index.ts, use-prompt-actions/submit.ts, use-message-stream/index.ts, use-message-stream/gateway-event.ts, use-session-actions/index.ts, use-session-state-cache.ts
- syncSessionStateToView appears in hook definitions and test files: use-session-actions/index.ts, use-session-actions.test.tsx, use-session-state-cache.ts, use-session-state-cache.test.tsx
- Test files use vi.fn() mocks for syncSessionStateToView

## Concepts
- Session state management
- updateSessionState
- syncSessionStateToView

## Files
- `./src/app/session/hooks/use-session-actions.test.tsx`
- `./src/app/session/hooks/use-session-state-cache.test.tsx`
- `./src/app/session/hooks/use-prompt-actions/submit.ts`
- `./src/app/session/hooks/use-prompt-actions/index.ts`
- `./src/app/session/hooks/use-session-actions/index.ts`
- `./src/app/session/hooks/use-session-state-cache.ts`
- `./src/app/session/hooks/use-message-stream/index.ts`
- `./src/app/session/hooks/use-message-stream/gateway-event.ts`

_Importance: 4 · Confidence: 1_
