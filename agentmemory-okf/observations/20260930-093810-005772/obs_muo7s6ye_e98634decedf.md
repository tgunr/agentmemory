---
type: FileRead
title: Read ContextUsagePanel component (partial)
description: First 60 of 138 lines of context-usage-panel.tsx
resource: agentmemory://observation/obs_muo7s6ye_e98634decedf
tags: ["React presentational component", "TypeScript props interface", "i18n internationalization", "context usage panel", "context-usage-panel", "fileread"]
timestamp: 2026-09-30T14:42:21.108833+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

Read the top portion of ContextUsagePanel.tsx, a presentational shell status bar popover component. It renders context usage statistics (tokens used/max, percent full, category breakdown, compressions) using i18n translations and compact number formatting. The breakdown data is fetched externally by the statusbar via useContextBreakdown so the popover opens with numbers already available.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/context-usage-panel.tsx
- Component: ContextUsagePanel (presentational React/TypeScript component)
- Props: breakdown (ContextBreakdown | null), loading (boolean), usage (UsageStats)
- Uses useI18n for translations under t.shell.statusbar.contextUsagePanel
- Maps breakdown categories to localized labels via copy.categories
- Computes segmentTotal from category tokens, falling back to contextUsed or 1
- Displays token summary, percent full, and compression count in the UI
- Total lines: 138, file size: 4937 bytes, output truncated at line 60

## Concepts
- React presentational component
- TypeScript props interface
- i18n internationalization
- context usage panel
- context-usage-panel

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/context-usage-panel.tsx`

_Importance: 3 · Confidence: 1_
