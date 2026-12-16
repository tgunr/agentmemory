---
type: file_edit
title: Update selection and reveal contracts in actions-popup.js
description: Refining documentation for selection state and reveal utility priority
resource: agentmemory://observation/obs_mxoo9c1i_e181898ebee8
tags: ["Selection contract", "Reveal contract", "DOM fallback", "API priority order", "file_edit"]
timestamp: 2026-12-15T12:22:41.718122+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The documentation for selection state consumption and the "Reveal in Finder" utility was updated to reflect changes in the underlying API implementation. This ensures developers understand the new priority order for selection objects and the fallback mechanism for file reveal actions.

## Facts
- Selection contract updated to prioritize window.CcAdminDesignSelection.getSelected() over window.CCSelection.getSelected().
- Selection item shape refined to include {id:"Category|subdir|file", name, source, category, subdir, file, ext, relPath, path, thumb}.
- Selection event listeners updated to include 'cc-design-selection-change' on window and 'cc:selectionchange' on document.
- Reveal contract updated to include window.CcRevealInFinder.reveal(item) and multiple aliases for window.CCReveal.reveal(item).
- Reveal fallback endpoint updated from '/admin/reveal.php' to a prioritized list: window.CC_REVEAL_ENDPOINT, window.CcRevealInFinder.endpoint, or 'http://127.0.0.1:8765/reveal'.

## Concepts
- Selection contract
- Reveal contract
- DOM fallback
- API priority order

## Files
- `actions-popup.js`

_Importance: 5 · Confidence: 1_
