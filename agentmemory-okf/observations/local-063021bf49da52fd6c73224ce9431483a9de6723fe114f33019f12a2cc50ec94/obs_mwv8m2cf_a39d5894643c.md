---
type: FileRead
title: Read project_tree.py implementation
description: Inspecting the _scope and project node construction logic
resource: agentmemory://observation/obs_mwv8m2cf_a39d5894643c
tags: ["TUI project tree", "data scoping", "node construction", "fileread"]
timestamp: 2026-11-24T21:59:22.719758+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 3
confidence: 1
---
# Summary

The agent used a terminal command to extract specific lines from tui_gateway/project_tree.py. This was done to understand how project nodes are built and scoped within the TUI gateway.

## Facts
- The _scope function extends scoped_ids with IDs from project_sessions.
- Tier 1 projects are explicitly handled to ensure they are shown even with zero sessions.
- Project nodes are constructed using _project_node with attributes like id, name, primary_path, repos, session count, and last active status.

## Concepts
- TUI project tree
- data scoping
- node construction

## Files
- `~/.hermes/hermes-agent/tui_gateway/project_tree.py`

_Importance: 3 · Confidence: 1_
