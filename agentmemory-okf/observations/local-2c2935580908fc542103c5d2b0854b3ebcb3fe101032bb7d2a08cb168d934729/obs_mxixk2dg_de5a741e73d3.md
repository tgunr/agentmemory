---
type: CommandRun
title: Inspected only_project_id handling in project_tree.py
description: Ran grep and sed on tui_gateway/project_tree.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxixk2dg_de5a741e73d3
tags: ["project tree building", "only_project_id filter", "TUI gateway session scoping", "commandrun"]
timestamp: 2026-12-11T11:56:21.892609+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command inspected how the only_project_id parameter filters the project tree in tui_gateway/project_tree.py. The code shows that when only_project_id is provided, the tree builder skips all other explicit projects and returns only the matching project's node, which matters for scoped project views in the TUI.

## Facts
- Command searched for "only_project_id" and displayed lines 470-545 of tui_gateway/project_tree.py
- Line 465 declares only_project_id: Optional[str] = None parameter
- Lines 517, 529, 587-588 use only_project_id to filter/skip projects during tree building
- When only_project_id is set, other explicit projects are skipped and result is narrowed to a single project node
- The function builds project nodes in tiers: explicit user-created projects first, then auto tiers

## Concepts
- project tree building
- only_project_id filter
- TUI gateway session scoping

## Files
- `~/.hermes/hermes-agent/tui_gateway/project_tree.py`

_Importance: 5 · Confidence: 1_
