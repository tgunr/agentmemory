---
type: discovery
title: Analyze status bar and gateway type implementation
description: Inspecting CLI and TUI status bar fields and session response types
resource: agentmemory://observation/obs_munyiyzz_ddaecf51e218
tags: ["status bar visibility", "background tasks", "session usage metrics", "TUI component architecture", "discovery"]
timestamp: 2026-09-30T10:23:14.349246+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 5
confidence: 1
---
# Summary

The user searched for background task handling in the CLI mixin and investigated the TUI status bar architecture. This provides a mapping between CLI metrics (bg_tasks) and TUI types (SessionUsageResponse, statusBarFields) to ensure consistency in status reporting.

## Facts
- hermes_cli/cli_status_bar_mixin.py tracks 'active_background_tasks' via bg_tasks attribute.
- SessionUsageResponse in ui-tui/src/gatewayTypes.ts includes metrics like active_subagents, avg_tps, and context usage.
- ui-tui implements status bar visibility via 'statusBarFields' (ReadonlySet<string>) in uiStore.ts and appChrome.tsx.
- The TUI 'statusBarFields' acts as a visibility filter for status-rule segments.

## Concepts
- status bar visibility
- background tasks
- session usage metrics
- TUI component architecture

## Files
- `hermes_cli/cli_status_bar_mixin.py`
- `ui-tui/src/gatewayTypes.ts`
- `ui-tui/src/app/uiStore.ts`
- `ui-tui/src/app/useConfigSync.ts`
- `ui-tui/src/app/interfaces.ts`
- `ui-tui/src/components/appLayout.tsx`
- `ui-tui/src/components/appChrome.tsx`

_Importance: 5 · Confidence: 1_
