---
type: conversation
title: Kanban Comment: Selection State Contract for Actions Popup
description: Defining the interface for /admin/actions-popup.js
resource: agentmemory://observation/obs_mxoo3pvs_4edeade27e3b
tags: ["singleton pattern", "event-driven selection", "DOM data attributes", "selection state synchronization", "interface contract", "conversation"]
timestamp: 2026-12-15T12:18:19.720514+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 7
confidence: 1
---
# Summary

A technical contract was documented via a kanban comment to ensure the new actions popup integrates with existing selection logic without rework. It specifies the required API (window object, events, and DOM attributes) for selection synchronization.

## Facts
- The popup `/admin/actions-popup.js` is a singleton that consumes selection via three prioritized methods.
- Method 1: `window.CCSelection` object with `getSelected()`, `onChange(fn)`, and `clear()`. Item shape: `{id, name, path, ...}`.
- Method 2: `cc:selectionchange` event on `document` with `detail.selected` array.
- Method 3: DOM fallback via `input[type=checkbox][data-cc-select]` with `data-cc-item-*` attributes.
- Selection order must be preserved (first-checked first) for the popup to function correctly.
- Popup behavior: Hidden when empty, positioned below `#cc-admin-bar`, applies to `selected[0]` only, dismissed by Escape.

## Concepts
- singleton pattern
- event-driven selection
- DOM data attributes
- selection state synchronization
- interface contract

## Files
- `/admin/actions-popup.js`

_Importance: 7 · Confidence: 1_
