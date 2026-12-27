---
type: FileRead
title: Connection switcher trigger and label components
description: apps/desktop/src/app/chat/sidebar/connection-switcher.tsx lines 258-335
resource: agentmemory://observation/obs_mtd98zid_07906f5df6ae
tags: ["React component", "icon-only trigger", "connection switcher", "fileread"]
timestamp: 2026-08-28T17:58:13.955556+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

Read the tail of connection-switcher.tsx covering the trigger and label subcomponents. The trigger has two render paths: an icon-only compact variant for the far-left sidebar gateway switch, and a full-width variant showing the active connection label. Also defines ManageGatewaysLabel and ConnectionLabel helpers.

## Facts
- ConnectionSwitcherTrigger supports iconOnly mode (compact 7x7 ghost button with glyph/spinner/globe) used for far-left sidebar gateway switch to avoid widening sidebar
- Non-iconOnly mode renders full-width ghost button with ConnectionLabel or title, chevron-down, and optional spinner
- ManageGatewaysLabel renders settings-gear icon plus truncated label in secondary text color
- ConnectionLabel renders ConnectionGlyph plus truncated connection.label with tooltip from connectionTooltip
- File is 335 lines total, 12058 bytes

## Concepts
- React component
- icon-only trigger
- connection switcher

## Files
- `apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 3 · Confidence: 1_
