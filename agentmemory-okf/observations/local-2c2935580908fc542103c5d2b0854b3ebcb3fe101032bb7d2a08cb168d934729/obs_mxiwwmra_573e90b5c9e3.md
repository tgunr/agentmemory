---
type: file_edit
title: Add MoveToProfileItems component to session actions menu
description: Patch inserted MoveToProfileItems before PortalMoveToProjectItems in session-actions-menu.tsx
resource: agentmemory://observation/obs_mxiwwmra_573e90b5c9e3
tags: ["React component", "session menu", "profile management", "Move to profile", "session-actions-menu", "file_edit"]
timestamp: 2026-12-11T11:38:08.566862+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A patch added the MoveToProfileItems React component to session-actions-menu.tsx, placing it immediately before PortalMoveToProjectItems. The component builds a profile target list from the store, filters out the session's current owner, refreshes profiles on mount, and handles moving a session to another profile with success/error notifications. This is the profile-side twin of MoveToProjectItems.

## Facts
- Tool: patch applied to /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx
- New function MoveToProfileItems({ kit, sessionId, profile }) renders the "Move to profile" submenu list
- Component excludes the session's current owner profile from targets using normalizeProfileKey comparison
- Calls refreshProfiles() in useEffect to re-read cached profile list when submenu opens
- On select, calls moveSessionToProfile(sessionId, targetProfile, currentProfile), then closeSessionTile and notify success
- Disabled item shows p.moveNoProfiles when no target profiles exist
- Patch status: ok, duration 1447ms, no error

## Concepts
- React component
- session menu
- profile management
- Move to profile
- session-actions-menu

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`

_Importance: 5 · Confidence: 1_
