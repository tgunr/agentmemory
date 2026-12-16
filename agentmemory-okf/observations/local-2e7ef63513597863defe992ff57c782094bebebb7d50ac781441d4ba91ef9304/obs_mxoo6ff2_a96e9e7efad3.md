---
type: file_edit
title: Patch actions-popup.js to restore focus
description: Updating button creation logic to handle focused actions
resource: agentmemory://observation/obs_mxoo6ff2_a96e9e7efad3
tags: ["DOM focus management", "event listener", "attribute selector", "data-cc-action", "file_edit"]
timestamp: 2026-12-15T12:20:26.126319+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The code in actions-popup.js was patched to include a block that restores focus to a previously focused action button. This prevents loss of focus when the action buttons container is updated or re-rendered.

## Facts
- Added logic to query for a button with a specific data-cc-action attribute
- Implements refocusing logic using els.buttons.querySelector
- The patch ensures that if focusedAction is provided, the corresponding button regains focus after being re-appended

## Concepts
- DOM focus management
- event listener
- attribute selector
- data-cc-action

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5447eff8/actions-popup.js`

_Importance: 5 · Confidence: 1_
