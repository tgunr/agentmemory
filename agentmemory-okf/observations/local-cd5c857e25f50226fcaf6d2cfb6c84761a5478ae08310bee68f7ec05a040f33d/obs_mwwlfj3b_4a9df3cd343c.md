---
type: Search
title: Search for ArrowRight keyboard events in tests
description: Locating test files using ArrowRight key events
resource: agentmemory://observation/obs_mwwlfj3b_4a9df3cd343c
tags: ["keyboard navigation", "fireEvent.keyDown", "i18n testing", "accessibility testing", "React Testing Library", "search"]
timestamp: 2026-11-25T20:45:59.015622+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The user searched for occurrences of "ArrowRight" keyboard events across the codebase, specifically targeting sidebar test files. This reveals how keyboard navigation is tested in menu components using fireEvent.

## Facts
- grep identified usage of "ArrowRight" in src/app/chat/sidebar/filter-menu.test.tsx, src/app/shell/model-catalog-menu.test.tsx, and src/components/pane-shell/tree/renderer/narrow-overlays.test.tsx
- In filter-menu.test.tsx, ArrowRight is used to navigate menu items (grouping, status) via fireEvent.keyDown
- Tests involve multi-language support (zh, ja, en) and accessibility roles like menuitem and menuitemradio

## Concepts
- keyboard navigation
- fireEvent.keyDown
- i18n testing
- accessibility testing
- React Testing Library

## Files
- `src/app/chat/sidebar/filter-menu.test.tsx`
- `src/app/shell/model-catalog-menu.test.tsx`
- `src/components/pane-shell/tree/renderer/narrow-overlays.test.tsx`

_Importance: 3 · Confidence: 1_
