---
type: CommandRun
title: Find status bar related files in desktop app
description: Case-insensitive filename search under apps/desktop/src
resource: agentmemory://observation/obs_mu9i0ver_9cd6834a9e8f
tags: ["file search", "status bar", "commandrun"]
timestamp: 2026-09-20T07:32:29.570343+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

A filename search for statusbar, status-bar, and status_bar variants returned nine matching files across the desktop app. These cover visibility tests, controls, context menus, hooks, system resource status bar, library utilities, and preference store.

## Facts
- Command executed in ~/.hermes/hermes-agent
- Matched 9 files under apps/desktop/src
- Paths include statusbar tests, controls, hooks, system resources, lib, and prefs store

## Concepts
- file search
- status bar

## Files
- `apps/desktop/src/app/shell/statusbar-visibility.test.tsx`
- `apps/desktop/src/app/shell/statusbar-controls.tsx`
- `apps/desktop/src/app/shell/statusbar-context-menu.test.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/app/shell/system-resources-statusbar.tsx`
- `apps/desktop/src/lib/statusbar.test.ts`
- `apps/desktop/src/lib/statusbar.tsx`
- `apps/desktop/src/store/statusbar-prefs.ts`
- `apps/desktop/src/store/statusbar-prefs.test.ts`

_Importance: 2 · Confidence: 1_
