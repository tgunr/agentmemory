---
type: file_edit
title: Convert sidebar gateway switcher to icon-only compact mode
description: Patching ConnectionSwitcher trigger in desktop app sidebar
resource: agentmemory://observation/obs_mtd5kgsi_13d3abc74a2e
tags: ["React component props", "Sidebar UI layout", "ConnectionSwitcher", "icon-only trigger pattern", "file_edit"]
timestamp: 2026-08-28T16:15:11.104275+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

The patch converted the sidebar gateway selector from an always-visible component into a compact icon-only popup trigger pinned to the far-left. The wrapper div gained a flex className and the ConnectionSwitcher received an iconOnly prop so clicking opens the gateway dropdown without forcing the sidebar wider. The component auto-hides when only one gateway is registered.

## Facts
- Modified /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx
- Added iconOnly prop to ConnectionSwitcher component
- Added flex className to wrapper div and removed inline label behavior
- Updated comment from Always-visible gateway selector to Compact pop-up gateway trigger
- Patch applied via replace mode, success: true, lint skipped

## Concepts
- React component props
- Sidebar UI layout
- ConnectionSwitcher
- icon-only trigger pattern

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 5 · Confidence: 1_
