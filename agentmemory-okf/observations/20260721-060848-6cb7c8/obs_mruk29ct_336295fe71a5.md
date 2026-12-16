---
type: file_edit
title: Implement cost display logic in appChrome
description: Updating TUI component to handle cost string formatting and visibility
resource: agentmemory://observation/obs_mruk29ct_336295fe71a5
tags: ["TUI rendering", "React component", "terminal width constraints", "string formatting", "file_edit"]
timestamp: 2026-07-21T11:13:36.217974+00:00
source: agentmemory
session_id: 20260721_060848_6cb7c8
importance: 5
confidence: 1
---
# Summary

The component was updated to include cost information in the UI. It calculates a formatted USD string and determines if it can be displayed based on terminal width and the `showCost` flag.

## Facts
- Added logic to format `usage.cost_usd` into a `$0.00` string format.
- Introduced `costText` and `showCostText` variables to manage cost display visibility.
- The cost text is designed to be rendered as a low-priority tail item when `display.show_cost` is enabled.
- Uses `fits` and `stringWidth` helper functions to ensure the text fits within terminal constraints.

## Concepts
- TUI rendering
- React component
- terminal width constraints
- string formatting

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/appChrome.tsx`

_Importance: 5 · Confidence: 1_
