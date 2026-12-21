---
type: file_edit
title: Added temporary diagnostic console.log to connection-switcher.tsx
description: Debug logging for gateway switcher bug in Hermes desktop app
resource: agentmemory://observation/obs_mtd8atav_b76364d6948f
tags: ["Temporary diagnostic logging", "Gateway switcher debugging", "React connection sidebar", "file_edit"]
timestamp: 2026-08-28T17:31:39.604567+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A temporary diagnostic console.log was injected into the connection-switcher React component to help diagnose a gateway switcher bug. The change logs connection counts, active connection ID, desktop bridge availability, and registry state. It is marked for removal once the bug is resolved. A lint check was skipped for .tsx files, and a partial-read warning was issued for the target file.

## Facts
- Inserted TEMP DIAGNOSTIC block with console.log('[GW-DIAG]', ...) after the connections useMemo in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- Diagnostic logs connections length, raw registry length, active connection ID, window.hermesDesktop bridge presence, and registry null/set state
- Comment states diagnostic should be removed after gateway switcher bug is resolved
- Patch succeeded; lint status skipped because no linter exists for .tsx files
- Warning: target file was previously read with offset/limit pagination (partial view); full file re-read recommended before overwriting

## Concepts
- Temporary diagnostic logging
- Gateway switcher debugging
- React connection sidebar

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 5 · Confidence: 1_
