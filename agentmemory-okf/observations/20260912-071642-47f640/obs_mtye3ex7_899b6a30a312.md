---
type: CommandRun
title: grep found all usages of $focusedStoredSessionId across desktop app
description: Searched TypeScript/TSX files under ~/.hermes/hermes-agent/apps/desktop/src
resource: agentmemory://observation/obs_mtye3ex7_899b6a30a312
tags: ["Zustand store", "$focusedStoredSessionId", "session-states", "commandrun"]
timestamp: 2026-09-12T12:57:01.750858+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

A terminal grep command located every non-test source file referencing $focusedStoredSessionId in the desktop app. The state lives in @/store/session-states and is consumed via Zustand's useStore/useStoreSelector across chat sidebar, chat index, preview tile, statusbar items hook, model picker overlay, and a session RPC dispatcher comment. This surfaces the core surfaces that track the currently focused stored session.

## Facts
- Command searched for "focusedStoredSessionId" in *.ts/*.tsx files, excluding tests and node_modules
- $focusedStoredSessionId is imported from '@/store/session-states'
- Usage in app/chat/sidebar/index.tsx: import at line 131, useStore at line 392
- Usage in app/chat/index.tsx: import at line 51, useStoreSelector at line 424 comparing focused session to storedId
- Usage in app/chat/preview-tile.tsx: comment at line 223 referencing the same derivation
- Usage in app/shell/hooks/use-statusbar-items.tsx: import at line 52, useStore at line 146, multiple comparisons and session matching logic at lines 168-221
- Usage in app/model-picker-overlay.tsx: import at line 21, useStore at line 44, passed as prop at line 60
- Referenced in comment in app/contrib/session-rpc-dispatcher.ts at line 8

## Concepts
- Zustand store
- $focusedStoredSessionId
- session-states

## Files
- `app/chat/sidebar/index.tsx`
- `app/chat/index.tsx`
- `app/chat/preview-tile.tsx`
- `app/shell/hooks/use-statusbar-items.tsx`
- `app/model-picker-overlay.tsx`
- `app/contrib/session-rpc-dispatcher.ts`

_Importance: 4 · Confidence: 1_
