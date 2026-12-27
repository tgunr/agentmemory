---
type: file_edit
title: Add providerUsage to StatusBarSegments in appChrome.tsx
description: ui-tui TUI status bar component patch
resource: agentmemory://observation/obs_mu9iia8g_b8a34c60e7fd
tags: ["TypeScript interface", "status bar segments", "TUI component", "file_edit"]
timestamp: 2026-09-20T07:46:01.934041+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

A patch modified appChrome.tsx to include a new providerUsage field in both the StatusBarSegments interface and the statusBarSegments factory function. The segment activates at terminal widths of 84 columns or more, matching the voice segment threshold. The change is additive and did not alter existing segment logic.

## Facts
- Added providerUsage: boolean to the StatusBarSegments TypeScript interface
- Added providerUsage: w >= 84 to the statusBarSegments function return object
- providerUsage shares the width threshold (>= 84 columns) with the voice segment
- Patch applied successfully; linting skipped because no linter exists for .tsx files

## Concepts
- TypeScript interface
- status bar segments
- TUI component

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 4 · Confidence: 1_
