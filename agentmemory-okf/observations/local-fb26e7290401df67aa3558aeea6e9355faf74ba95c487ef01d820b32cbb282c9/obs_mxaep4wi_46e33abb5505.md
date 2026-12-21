---
type: file_edit
title: Remove duplicate activeGatewayProfile declaration in statusbar hook
description: Patch to use-statusbar-items.tsx simplified a profile-project tree memo
resource: agentmemory://observation/obs_mxaep4wi_46e33abb5505
tags: ["React hooks", "useStore", "useMemo", "profile filtering", "statusbar popup", "file_edit"]
timestamp: 2026-12-05T12:46:16.338625+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 5
confidence: 1
---
# Summary

A patch removed an extra activeGatewayProfile store subscription from the statusbar items hook so the component can use an existing binding while memoizing the filtered project tree. This is intended to avoid duplicate declaration or state setup for the active profile in all-profiles mode.

## Facts
- Patch tool reported success with no error and status ok.
- Edited /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx.
- The patch removed an explicit const activeGatewayProfile = useStore($activeGatewayProfile) declaration from the edited block.
- The remaining profileProjectTree useMemo still filters the project tree to keep profile-less rows and rows matching the active gateway profile.
- Context: the statusbar popup shows the current profile's projects, while all-profiles mode can include every profile's projects; profile-less rows are kept for the gateway's own home.
- The edit assumes activeGatewayProfile is already in scope elsewhere in the component; the removed line was the declaration shown in the patch.
- Lint was skipped because no linter is configured for .tsx files.

## Concepts
- React hooks
- useStore
- useMemo
- profile filtering
- statusbar popup

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
