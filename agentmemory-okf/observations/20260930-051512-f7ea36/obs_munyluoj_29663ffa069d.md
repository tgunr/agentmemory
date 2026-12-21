---
type: file_edit
title: Add Kilo provider usage meter to appChrome.tsx
description: Modified TUI status bar component to render provider_usage
resource: agentmemory://observation/obs_munyluoj_29663ffa069d
tags: ["TUI status bar", "provider usage meter", "Kilo sessions", "conditional rendering", "file_edit"]
timestamp: 2026-09-30T10:25:28.721264+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 5
confidence: 1
---
# Summary

A patch added Kilo-specific provider usage display to the Hermes TUI status bar. The new code reads usage.provider_usage from the collector feed and conditionally renders it alongside existing latency and TPS metrics, self-hiding for non-Kilo providers.

## Facts
- Patch applied to /Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx
- Added providerUsageText and showProviderUsage variables after the existing showTps block at line ~680
- Provider usage renders only when segs.providerUsage flag is set, ok('provider_usage') passes, text is non-empty, and it fits in available width
- Server attaches provider_usage only for Kilo sessions read from the collector feed, so it self-hides for other providers
- Lint status: skipped (no linter for .tsx files)
- Patch succeeded

## Concepts
- TUI status bar
- provider usage meter
- Kilo sessions
- conditional rendering

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 5 · Confidence: 1_
