---
type: file_edit
title: Implement descendant activity roll-up in project tree
description: Modifying tui_gateway/project_tree.py to aggregate metrics up the hierarchy
resource: agentmemory://observation/obs_mwwl0qoc_4cfc3387add6
tags: ["data aggregation", "tree traversal", "cycle detection", "hierarchical roll-up", "file_edit"]
timestamp: 2026-11-25T20:34:29.004078+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 7
confidence: 1
---
# Summary

The edit modifies the project tree generation logic to ensure parent projects reflect the aggregated usage and activity metrics of their descendants. This allows the UI to show cumulative costs and token usage for top-level project nodes.

## Facts
- Introduced `_roll_up_descendants` helper function.
- Rolls up `totalTokens`, `totalCostUsd`, and `lastActive` from children to ancestors.
- Prevents infinite recursion using a `seen` set to detect parent_id cycles.
- Maintains `sessionCount` at the project level for UI pagination logic.

## Concepts
- data aggregation
- tree traversal
- cycle detection
- hierarchical roll-up

## Files
- `tui_gateway/project_tree.py`

_Importance: 7 · Confidence: 1_
