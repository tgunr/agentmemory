---
type: FileRead
title: Read project_tree.py snippet
description: Inspecting logic for project label disambiguation and tier handling
resource: agentmemory://observation/obs_mwv8na34_40c8ac94b6ac
tags: ["label disambiguation", "project tiering", "TUI project tree", "fileread"]
timestamp: 2026-11-24T22:00:19.408975+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 3
confidence: 1
---
# Summary

The user inspected the logic responsible for organizing projects in the TUI. The code handles label collision for auto-generated projects and manages 'homeless' projects that don't fall into specific tiers.

## Facts
- Lines 493-505 of tui_gateway/project_tree.py were extracted
- The code uses _disambiguate_labels for auto-project basenames to prevent collisions
- Homeless projects (Tier 0) are sorted by _session_time and inserted at the start of the result list

## Concepts
- label disambiguation
- project tiering
- TUI project tree

## Files
- `~/.hermes/hermes-agent/tui_gateway/project_tree.py`

_Importance: 3 · Confidence: 1_
