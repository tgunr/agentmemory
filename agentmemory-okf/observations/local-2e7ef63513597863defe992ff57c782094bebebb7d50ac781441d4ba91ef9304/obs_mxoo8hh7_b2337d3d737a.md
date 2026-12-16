---
type: FileRead
title: Read design-selection.js
description: Inspecting the admin-mode design selection logic
resource: agentmemory://observation/obs_mxoo8hh7_b2337d3d737a
tags: ["Admin-mode design selection", "CustomEvent API", "Data attributes markup contract", "JavaScript Map for ordered selection", "fileread"]
timestamp: 2026-12-15T12:22:02.107332+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The user read the implementation of design-selection.js to understand how the admin-mode selection mechanism works. The script manages a collection of selected design records and provides a public API for manipulating and listening to selection changes.

## Facts
- File implements a global API: window.CcAdminDesignSelection
- The selection state is managed via a Map to preserve insertion order
- Selection ID format follows "Category|subdir|file"
- Uses 'cc-design-selection-change' CustomEvent for change notifications
- Markup requires specific data attributes: data-cc-design-id, data-cc-design-name, data-cc-design-path, etc.

## Concepts
- Admin-mode design selection
- CustomEvent API
- Data attributes markup contract
- JavaScript Map for ordered selection

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_e30ffb16/work/design-selection.js`

_Importance: 5 · Confidence: 1_
