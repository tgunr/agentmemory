---
type: FileRead
title: Read admin actions popup script
description: /Volumes/alpha/sites/cc/admin/actions-popup.js
resource: agentmemory://observation/obs_mxp79asc_2ba995a8ce65
tags: ["bulk action UI", "selection state management", "event-driven selection", "admin interface", "window selection stores", "fileread"]
timestamp: 2026-12-15T21:14:32.796440+00:00
source: agentmemory
session_id: local-fa13b3d5d4f55e065843b2008cec7c16f0a28f6aa138336018dd268f71024363
importance: 4
confidence: 1
---
# Summary

I read the implementation details of the admin actions popup script. This script handles UI for bulk actions and defines how the system consumes selection state from various stores and DOM fallbacks.

## Facts
- The script manages a popup bar for bulk actions on selected items in admin mode.
- Selection order is preserved and actions run once per selected item.
- The script prioritizes selection state from window.CcAdminCatSelection and window.CcAdminDesignSelection.
- Selection state is communicated via 'cc-cat-selection-change' and 'cc-design-selection-change' window events.
- Includes a reveal contract for "Reveal in Finder" functionality via window.CcRevealInFinder.

## Concepts
- bulk action UI
- selection state management
- event-driven selection
- admin interface
- window selection stores

## Files
- `/Volumes/alpha/sites/cc/admin/actions-popup.js`

_Importance: 4 · Confidence: 1_
