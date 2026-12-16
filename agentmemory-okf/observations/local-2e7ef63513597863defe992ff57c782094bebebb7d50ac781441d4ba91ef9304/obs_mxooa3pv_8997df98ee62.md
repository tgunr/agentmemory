---
type: file_edit
title: Refactor selection change handling in actions-popup.js
description: Migrate from global CCSelection to selectionStore() and add event listener
resource: agentmemory://observation/obs_mxooa3pv_8997df98ee62
tags: ["event listener pattern", "selection store", "refactoring global state", "file_edit"]
timestamp: 2026-12-15T12:23:17.587813+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The code was updated to use a more local selectionStore instead of relying on the global window object for selection changes. Additionally, a new window-level event listener was added to ensure compatibility with the design selection change event.

## Facts
- Replaced global window.CCSelection check with call to selectionStore()
- Added window event listener for 'cc-design-selection-change'
- Maintained existing 'cc:selectionchange' document listener

## Concepts
- event listener pattern
- selection store
- refactoring global state

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5447eff8/actions-popup.js`

_Importance: 5 · Confidence: 1_
