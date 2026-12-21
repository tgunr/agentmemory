---
type: file_edit
title: Add iconOnly prop to ConnectionSwitcher component
description: Modified function signature in connection-switcher.tsx
resource: agentmemory://observation/obs_mtd5jzq7_abfc6495fcc7
tags: ["React component props", "TypeScript function signature", "file_edit"]
timestamp: 2026-08-28T16:14:48.985988+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

A patch edit added an iconOnly boolean prop (defaulting to false) to the ConnectionSwitcher React component's function signature and TypeScript type annotation. The change supports an icon-only display mode for the connection switcher UI. A warning notes the file was previously read with pagination, so a full re-read is advised before overwriting.

## Facts
- Added iconOnly = false parameter to ConnectionSwitcher function signature
- Updated TypeScript type to include iconOnly?: boolean
- File modified: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- Lint check skipped: no linter for .tsx files

## Concepts
- React component props
- TypeScript function signature

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 4 · Confidence: 1_
