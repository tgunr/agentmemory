---
type: file_edit
title: Add ConnectionSwitcher to sidebar group content
description: Inserted gateway selector before SidebarMenu in sidebar/index.tsx
resource: agentmemory://observation/obs_mtd4vmll_286dc57374a7
tags: ["React component", "UI sidebar", "ConnectionSwitcher", "SidebarGroupContent", "file_edit"]
timestamp: 2026-08-28T15:55:52.228126+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

A ConnectionSwitcher component was inserted into SidebarGroupContent immediately before SidebarMenu in the chat sidebar. The gateway selector stays pinned at the top of the sidebar, independent of the profile/fleet rail, so switching gateways never requires widening the sidebar, and it auto-hides when only one gateway is registered. Linting was skipped because no linter is configured for .tsx files.

## Facts
- Modified file: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx
- Added ConnectionSwitcher component wrapped in a div with classes px-0.5 pb-1.5 pt-0.5
- onConnect navigates to `${SETTINGS_ROUTE}?tab=connections`
- Added comment explaining the gateway selector is always visible, independent of profile/fleet rail, and auto-hides with one gateway
- Patch applied in replace mode; lint status skipped (no linter for .tsx files)

## Concepts
- React component
- UI sidebar
- ConnectionSwitcher
- SidebarGroupContent

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 5 · Confidence: 1_
