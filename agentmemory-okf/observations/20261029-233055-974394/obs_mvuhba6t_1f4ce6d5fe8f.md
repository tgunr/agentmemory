---
type: file_edit
title: Added MoveToProfileItems component to session actions menu
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx
resource: agentmemory://observation/obs_mvuhba6t_1f4ce6d5fe8f
tags: ["React component", "session menu", "move session to profile", "useEffect", "TypeScript", ".tsx", "file_edit"]
timestamp: 2026-10-30T04:35:27.698766+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

A patch added the MoveToProfileItems React component to the session actions menu, enabling users to move a chat to a different profile. The component filters out the current owner profile, refreshes profiles lazily when the submenu opens, and handles success by closing the session tile and showing a notification, or errors via notifyError. The change is isolated to session-actions-menu.tsx and passed without lint issues.

## Facts
- Patch inserted MoveToProfileItems component before useSessionActions in session-actions-menu.tsx
- Component is the profile-side twin of MoveToProjectItems, rendering a list of profiles in the session menu's "Move to profile" submenu
- The session's current owner profile is excluded from targets; moving to the same profile is a no-op the backend refuses
- useEffect calls refreshProfiles() on mount to re-read the cached profile list when the submenu opens
- On selection: triggerHaptic('selection'), call moveSessionToProfile(sessionId, targetProfile, currentProfile), closeSessionTile on success, notifyError on failure
- Returns a disabled kit.Item with p.moveNoProfiles when targets.length === 0
- Lint status: skipped (no linter for .tsx files)

## Concepts
- React component
- session menu
- move session to profile
- useEffect
- TypeScript
- .tsx

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`

_Importance: 5 · Confidence: 1_
