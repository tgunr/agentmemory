---
type: file_edit
title: Add cross-profile pulse polling hook to desktop controller
description: Modified desktop-controller.tsx to add a second useEffect for cross-profile session monitoring
resource: agentmemory://observation/obs_mrylgp9r_b1797ed6c5b1
tags: ["React useEffect", "visibilitychange polling", "cross-profile session monitoring", "desktop controller", "file_edit"]
timestamp: 2026-07-24T07:03:54.323137+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 5
confidence: 1
---
# Summary

A patch added a cross-profile pulse monitor useEffect to desktop-controller.tsx, supplementing the existing messaging sessions polling effect. The new hook polls refreshCrossProfilePulse() while the window is visible and the gateway is open, firing immediately on mount so freshly-opened desktops detect other profiles' finished sessions without an 8s delay. This addresses the limitation that the gateway only delivers session.info for the active profile's socket.

## Facts
- Added a new useEffect block after the existing messaging sessions polling effect in desktop-controller.tsx
- The new effect calls refreshCrossProfilePulse() at CROSS_PROFILE_POLL_INTERVAL_MS intervals when the gateway is open and the window is visible
- The effect fires tick() immediately on mount to detect finished sessions in other profiles without waiting for the first interval
- The gateway only delivers session.info for the active profile's socket, so background profiles need polling to detect finished/attention sessions
- Patch succeeded; lint was skipped (no linter for .tsx files)

## Concepts
- React useEffect
- visibilitychange polling
- cross-profile session monitoring
- desktop controller

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/desktop-controller.tsx`

_Importance: 5 · Confidence: 1_
