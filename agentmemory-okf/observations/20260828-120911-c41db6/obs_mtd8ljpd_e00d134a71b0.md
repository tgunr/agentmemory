---
type: file_edit
title: Temporarily replace ConnectionSwitcher with test button
description: Debugging sidebar gateway switcher rendering in chat/sidebar/index.tsx
resource: agentmemory://observation/obs_mtd8ljpd_e00d134a71b0
tags: ["React TSX debugging", "DropdownMenu render isolation", "ConnectionSwitcher", "chat sidebar layout", "file_edit"]
timestamp: 2026-08-28T17:40:00.381884+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A temporary debug edit replaced the ConnectionSwitcher component in the chat sidebar with a visible plain button. This isolates whether the DropdownMenu render is broken while preserving the surrounding layout. The edit reports success, with lint skipped because no linter is configured for .tsx files.

## Facts
- Edited /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx
- Replaced the ConnectionSwitcher component with a temporary plain button inside the same bordered container
- The button uses lime border, black background, lime text, full width, and 4px padding
- Button click logs [GW-TEST] clicked via console.log
- Comment states the test isolates a DropdownMenu render issue
- Previous implementation navigated to ${SETTINGS_ROUTE}?tab=connections on connect

## Concepts
- React TSX debugging
- DropdownMenu render isolation
- ConnectionSwitcher
- chat sidebar layout

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 4 · Confidence: 1_
