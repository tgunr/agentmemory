---
type: FileRead
title: Read use-statusbar-items.tsx lines 400-520
description: Inspect client/backend version statusbar items and core left items
resource: agentmemory://observation/obs_mv2p1n1u_3160b7aac7cd
tags: ["React hooks", "statusbar items", "version status", "fileread"]
timestamp: 2026-10-10T17:54:21.807023+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

The inspected section defines version statusbar entries for client and remote backend targets, including update availability, applying state, labels, tooltips, and dependency arrays. It also begins the core left statusbar item list with command center, gateway switcher, and profile switcher entries.

## Facts
- Viewed ~/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx lines 400-520
- Client version item resolves status with resolveVersionStatus using desktop app version and update status
- Backend version item only renders in remote mode and uses statusSnapshot.version plus backend update status
- Both version items set lockedVisible true and onSelect opens the update overlay
- Core left statusbar items include command center, gateway switcher, and profile switcher

## Concepts
- React hooks
- statusbar items
- version status

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
