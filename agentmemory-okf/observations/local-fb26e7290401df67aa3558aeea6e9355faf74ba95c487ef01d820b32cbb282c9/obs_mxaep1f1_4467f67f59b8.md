---
type: Search
title: Search for activeGatewayProfile in statusbar items hook
description: search_files in use-statusbar-items.tsx returned 2 matches
resource: agentmemory://observation/obs_mxaep1f1_4467f67f59b8
tags: ["search_files", "useStore", "gateway profile", "React hook", "statusbar items", "search"]
timestamp: 2026-12-05T12:46:11.821108+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 3
confidence: 1
---
# Summary

A search for the activeGatewayProfile store binding in the desktop app's statusbar items hook returned two identical occurrences, one at line 184 and another at line 336. This indicates the hook defines or uses the same active gateway profile selector in two separate code paths within the file, which may be relevant for understanding the statusbar's gateway profile logic.

## Facts
- Pattern searched: "const activeGatewayProfile = useStore"
- 2 matches found in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Match 1 at line 184: "const activeGatewayProfile = useStore($activeGatewayProfile)"
- Match 2 at line 336: "const activeGatewayProfile = useStore($activeGatewayProfile)"

## Concepts
- search_files
- useStore
- gateway profile
- React hook
- statusbar items

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_
