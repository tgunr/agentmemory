---
type: file_edit
title: Add provider usage text display to appChrome status bar
description: ui-tui/src/components/appChrome.tsx
resource: agentmemory://observation/obs_munylvg8_8ec0622aab1b
tags: ["React conditional rendering", "status bar component", "provider usage metrics", "file_edit"]
timestamp: 2026-09-30T10:25:29.718131+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 5
confidence: 1
---
# Summary

A patch modified appChrome.tsx to insert a new conditional rendering block for provider usage metrics immediately after the existing TPS display block. The addition shows providerUsageText with accent coloring and a pipe separator, extending the status bar's metric display capabilities following the established pattern.

## Facts
- Added showProviderUsage conditional block after showTps block at line 845
- New block renders Text with color t.color.accent, pipe separator, and providerUsageText
- Follows same pattern as existing showTps block using muted color
- Lint skipped: No linter for .tsx files
- Patch applied successfully to resolved path

## Concepts
- React conditional rendering
- status bar component
- provider usage metrics

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 5 · Confidence: 1_
