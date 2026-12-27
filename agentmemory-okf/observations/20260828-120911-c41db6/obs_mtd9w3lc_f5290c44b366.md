---
type: file_edit
title: Removed early-return guard that hid connection switcher on empty registry
description: connection-switcher.tsx no longer returns null when connections.length <= 1
resource: agentmemory://observation/obs_mtd9w3lc_f5290c44b366
tags: ["connection switcher", "gateway switching", "degraded boot", "early return guard", "UI conditional rendering", "file_edit"]
timestamp: 2026-08-28T18:16:12.335011+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The patch removed an early-return guard in connection-switcher.tsx that hid the gateway switcher whenever the connections registry had one or zero entries. This made switching impossible exactly when users needed it—during a fresh launch or degraded boot where the registry wasn't yet populated. The switcher trigger now always renders, and the dropdown gracefully handles stale or empty lists.

## Facts
- Replaced `if (connections.length <= 1) { return null }` with a comment block explaining the change
- The guard previously hid the switcher during degraded boot / "Resume failed" state when the connections registry wasn't yet populated
- The connection-switcher trigger now always renders; the dropdown handles stale or empty connection lists gracefully
- File modified: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- Patch succeeded; lint skipped (no linter for .tsx files); warning notes the file was previously read with offset/limit pagination

## Concepts
- connection switcher
- gateway switching
- degraded boot
- early return guard
- UI conditional rendering

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 5 · Confidence: 1_
