---
type: file_edit
title: Added providerUsage threshold to appChrome width tiers
description: Patch in /Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx
resource: agentmemory://observation/obs_munyltxe_b7b151ba37a9
tags: ["TUI layout thresholds", "TypeScript React TSX component", "provider usage metric", "file_edit"]
timestamp: 2026-09-30T10:25:27.743810+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 2
confidence: 1
---
# Summary

A patch added a providerUsage width tier to the appChrome component. This updates the UI threshold map so provider usage can trigger the intended styling or state at a width threshold of 92.

## Facts
- Edited /Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx.
- Added providerUsage: w >= 92 to the width threshold object, immediately before latency.
- Existing thresholds remained: bg w >= 88, subagents w >= 92, cacheHit w >= 96, latency w >= 104, tps w >= 110.
- Lint was skipped because no linter is configured for .tsx files.

## Concepts
- TUI layout thresholds
- TypeScript React TSX component
- provider usage metric

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 2 · Confidence: 1_
