---
type: CommandRun
title: git diff reveals profile-based project tree filtering
description: Ran git diff on use-statusbar-items.tsx in hermes-agent
resource: agentmemory://observation/obs_mxiw8me0_5412e6c1a824
tags: ["React useMemo filtering", "profile-based project tree scoping", "TypeScript shell hook", "commandrun"]
timestamp: 2026-12-11T11:19:28.344139+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A git diff showed that use-statusbar-items.tsx now narrows the statusbar projects popup to the active gateway profile's projects, keeping profile-less rows for the gateway's own home. This prevents the all-profiles menu from becoming unwieldy while preserving projectless profile visibility.

## Facts
- Modified file: apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Added useMemo-derived profileProjectTree filtering projectTree by activeGatewayProfile or profile-less rows
- Changed projects menu hidden condition from projectTree.length to profileProjectTree.length
- Changed buildProjectHierarchyMenuItems input from projectTree to profileProjectTree
- Command exit code 0, no error; diff applied cleanly

## Concepts
- React useMemo filtering
- profile-based project tree scoping
- TypeScript shell hook

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
