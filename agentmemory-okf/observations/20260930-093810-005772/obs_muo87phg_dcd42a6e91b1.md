---
type: Search
title: Search imports and render calls in statusbar visibility test
description: Inspection of test file dependencies and render usage
resource: agentmemory://observation/obs_muo87phg_dcd42a6e91b1
tags: ["React Testing Library", "Vitest", "statusbar visibility", "search"]
timestamp: 2026-09-30T14:54:24.962085+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 2
confidence: 1
---
# Summary

The search retrieved the top portion of the statusbar visibility test file, revealing its imports and test setup dependencies. It imports StatusbarControls and statusbar preference atoms/actions, indicating tests exercise visibility toggling and DOM rendering behavior.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-visibility.test.tsx
- Pattern: import|render\(
- 22 total matches found (truncated; 12 shown)
- Imports include testing-library/react, react-router, vitest, statusbar-controls, statusbar-prefs store, and jsdom test stubs

## Concepts
- React Testing Library
- Vitest
- statusbar visibility

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-visibility.test.tsx`

_Importance: 2 · Confidence: 1_
