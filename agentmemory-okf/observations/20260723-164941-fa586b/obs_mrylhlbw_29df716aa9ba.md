---
type: CommandRun
title: Cross-profile pulse monitor added to desktop controller
description: git diff of desktop-controller.tsx and use-session-list-actions.ts
resource: agentmemory://observation/obs_mrylhlbw_29df716aa9ba
tags: ["Cross-profile polling", "Session state management", "React useEffect timer", "Visibility API", "commandrun"]
timestamp: 2026-07-24T07:04:35.893833+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 6
confidence: 1
---
# Summary

A git diff revealed the addition of a cross-profile pulse monitor in the desktop app. It polls non-active profile sessions every 8 seconds to detect finished or attention-needing sessions, since the websocket gateway only delivers session.info for the active profile. The useSessionListActions hook was extended with new state selectors and setters for attention and finished session IDs.

## Facts
- Added CROSS_PROFILE_POLL_INTERVAL_MS = 8_000 constant in desktop-controller.tsx
- Added useEffect that calls refreshCrossProfilePulse every 8s when document is visible and gatewayState is 'open'
- Effect fires immediately on mount and on visibilitychange; cleaned up on unmount
- use-session-list-actions.ts now imports $activeProfile, $attentionSessionIds, $finishedSessionIds, setSessionAttention, setSessionFinished
- Gateway only delivers session.info for the active profile's socket, so background profiles require polling to detect finished/attention sessions

## Concepts
- Cross-profile polling
- Session state management
- React useEffect timer
- Visibility API

## Files
- `apps/desktop/src/app/desktop-controller.tsx`
- `apps/desktop/src/app/session/hooks/use-session-list-actions.ts`

_Importance: 6 · Confidence: 1_
