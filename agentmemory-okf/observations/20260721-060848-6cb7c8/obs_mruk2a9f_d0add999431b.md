---
type: file_edit
title: Add cost text visibility logic to appChrome
description: Updating UI component to handle cost text display constraints
resource: agentmemory://observation/obs_mruk2a9f_d0add999431b
tags: ["UI layout constraints", "Terminal width calculation", "conditional rendering", "React components", "file_edit"]
timestamp: 2026-07-21T11:13:37.392149+00:00
source: agentmemory
session_id: 20260721_060848_6cb7c8
importance: 5
confidence: 1
---
# Summary

The component `appChrome.tsx` was updated to include conditional display logic for cost information. This ensures that cost text is only shown if it fits within the available terminal width, preventing UI overflow.

## Facts
- Added a constant `showCostText` to determine visibility of cost information.
- Visibility is based on the existence of `costText` and whether it fits within terminal width using `fits(SEP + stringWidth(costText))`.
- The logic follows the pattern established for `showDevCredits`.

## Concepts
- UI layout constraints
- Terminal width calculation
- conditional rendering
- React components

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 5 · Confidence: 1_
