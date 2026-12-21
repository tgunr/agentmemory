---
type: file_edit
title: Filter statusbar project tree by active gateway profile
description: Patch added profile filtering in use-statusbar-items.tsx
resource: agentmemory://observation/obs_mxaeoyzi_37d769585ae9
tags: ["React hooks", "useMemo memoization", "store selector", "profile filtering", "statusbar UI", "file_edit"]
timestamp: 2026-12-05T12:46:08.670019+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 5
confidence: 1
---
# Summary

A patch to the statusbar items hook added a profile-scoped project tree before the existing project name memo. It is meant to prevent the statusbar popup from listing every profile's projects in all-profiles mode while retaining profileless entries. The edit completed successfully, though lint and full-file coverage were not available.

## Facts
- Patched /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx to read activeGatewayProfile with useStore($activeGatewayProfile).
- Added a useMemo named profileProjectTree that filters projectTree to projects where project.profile is absent or equals activeGatewayProfile.
- The filter keeps profile-less rows so gateway-home projects remain visible; intent is to narrow the statusbar popup in all-profiles mode.
- The patch succeeded; lint was skipped because no linter is configured for .tsx files.
- The patch tool warned that the file had been read with offset/limit pagination, so only a partial view was available.
- The shown new_string still computes projectName from projectTree, not profileProjectTree.

## Concepts
- React hooks
- useMemo memoization
- store selector
- profile filtering
- statusbar UI

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
