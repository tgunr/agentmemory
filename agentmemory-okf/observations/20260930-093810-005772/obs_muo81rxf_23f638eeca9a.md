---
type: FileRead
title: Read session-context-rail.tsx lines 106-155
description: sessionContextFields function and SessionContextRail component start
resource: agentmemory://observation/obs_muo81rxf_23f638eeca9a
tags: ["React component", "session context UI", "status bar rail", "degradation handling", "i18n", "store hooks", "fileread"]
timestamp: 2026-09-30T14:49:48.192182+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

Read the middle portion of the session context rail component. The excerpt shows a pure function that renders three status-bar readouts with explicit degradation handling for missing registry labels, local-only topologies, and scoped projects, followed by the React component that wires it to i18n and MobX-style stores. This matters because it captures the UI degradation contract for the session context status bar.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx
- Total lines: 414, file size: 17024 bytes, excerpt shows lines 106-155
- sessionContextFields computes three status-bar readouts: gateway, profile, project
- Gateway fallback: uses gateway.label, or copy.thisDevice if mode is 'local', else null
- Project logic distinguishes Home/overview scope (allProjects label) from scoped-but-unlabeled projects (null)
- SessionContextRail initializes i18n copy and subscribes to stores: $sessionContext, $showAllProfiles, $activeGatewayProfile, $profiles

## Concepts
- React component
- session context UI
- status bar rail
- degradation handling
- i18n
- store hooks

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/session-context-rail.tsx`

_Importance: 3 · Confidence: 1_
