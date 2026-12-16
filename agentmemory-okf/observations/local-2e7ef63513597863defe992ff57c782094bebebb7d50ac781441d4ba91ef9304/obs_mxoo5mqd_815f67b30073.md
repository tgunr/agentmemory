---
type: FileRead
title: Read admin actions popup script
description: Inspecting /admin/actions-popup.js documentation and implementation
resource: agentmemory://observation/obs_mxoo5mqd_815f67b30073
tags: ["admin actions popup", "selection state management", "reveal in finder", "DOM data attributes", "plugin registration pattern", "fileread"]
timestamp: 2026-12-15T12:19:48.949943+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The user read the source code for the Carlton Crafted admin actions popup script. This reveals the technical contract for how selection state is consumed and how the reveal functionality is implemented.

## Facts
- The script manages a popup bar for admin actions on selection-based pages.
- Actions apply to the first selected item only, even if multiple are selected.
- Selection is tracked via window.CCSelection, 'cc:selectionchange' events, or DOM checkboxes with data-cc-* attributes.
- The "Reveal in Finder" action follows a specific fallback hierarchy, defaulting to a POST to window.CC_REVEAL_ENDPOINT or /admin/reveal.php.
- New actions can be added via window.CCActionsPopup.registerAction.

## Concepts
- admin actions popup
- selection state management
- reveal in finder
- DOM data attributes
- plugin registration pattern

## Files
- `/admin/actions-popup.js`

_Importance: 5 · Confidence: 1_
