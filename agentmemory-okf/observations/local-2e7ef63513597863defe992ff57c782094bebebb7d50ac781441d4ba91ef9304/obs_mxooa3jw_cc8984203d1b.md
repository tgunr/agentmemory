---
type: file_edit
title: Expand selection detection logic in actions-popup.js
description: Update nodeHasSelection to include design-specific attributes
resource: agentmemory://observation/obs_mxooa3jw_cc8984203d1b
tags: ["DOM selection detection", "Attribute selectors", "JavaScript DOM manipulation", "file_edit"]
timestamp: 2026-12-15T12:23:17.372866+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The nodeHasSelection function was expanded to support design-specific selection attributes. This allows the popup actions to recognize elements marked with design-related data attributes.

## Facts
- Modified nodeHasSelection to check for 'data-cc-design-select' and 'data-cc-design-id' attributes.
- Updated the querySelector logic to include these new selection attributes.
- The change ensures design-related elements are correctly identified as part of a selection.

## Concepts
- DOM selection detection
- Attribute selectors
- JavaScript DOM manipulation

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5447eff8/actions-popup.js`

_Importance: 5 · Confidence: 1_
