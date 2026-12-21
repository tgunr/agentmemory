---
type: file_edit
title: Add refreshCrossProfilePulse to session list actions
description: desktop-controller.tsx destructuring update
resource: agentmemory://observation/obs_mrylgj0v_bdf89efbc60f
tags: ["React hooks", "useSessionListActions", "destructuring assignment", "session management", "file_edit"]
timestamp: 2026-07-24T07:03:46.244916+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 5
confidence: 1
---
# Summary

A new `refreshCrossProfilePulse` action was added to the destructured hook return in desktop-controller.tsx. The change extends the session list actions available in the desktop controller component alongside existing refresh and load-more functions.

## Facts
- Added `refreshCrossProfilePulse,` to destructured variables from `useSessionListActions({ profileScope })`
- Inserted line after `refreshCronJobs,` and before `refreshMessagingSessions,` at line ~403
- Patch applied successfully to /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx
- Linting skipped: no linter configured for .tsx files

## Concepts
- React hooks
- useSessionListActions
- destructuring assignment
- session management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx`

_Importance: 5 · Confidence: 1_
