---
type: file_edit
title: Add Gateway label to active connection in sidebar switcher
description: Edited connection-switcher.tsx to show Gateway: before ConnectionLabel
resource: agentmemory://observation/obs_mtd9f43w_635354e4cab3
tags: ["React TSX conditional rendering", "Tailwind CSS styling", "connection switcher UI", "file_edit"]
timestamp: 2026-08-28T18:02:59.848978+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

The sidebar connection switcher was updated so an active connection is explicitly prefixed with Gateway: alongside the existing ConnectionLabel. This clarifies which connection is active in the chat sidebar while preserving spinner and title fallback behavior.

## Facts
- Patched /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- When activeConnection exists, the switcher now renders a span with text Gateway: using classes shrink-0 font-medium text-(--ui-text-primary) before ConnectionLabel
- Existing pending Loader2 spinner and truncate title fallback remain unchanged
- Patch succeeded with a diff showing the added fragment wrapper around Gateway label and ConnectionLabel; lint was skipped for .tsx
- Tool warned the file was previously read with offset/limit pagination and should be fully re-read before overwrite

## Concepts
- React TSX conditional rendering
- Tailwind CSS styling
- connection switcher UI

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 4 · Confidence: 1_
