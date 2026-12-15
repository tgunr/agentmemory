---
type: file_edit
title: Add parent_id to projects contracts
description: Updating projects_pets.py to support nested projects
resource: agentmemory://observation/obs_mwwl0irp_d0a3505e9a27
tags: ["hierarchical data structures", "data contracts", "nesting", "parent-child relationship", "file_edit"]
timestamp: 2026-11-25T20:34:18.757570+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 7
confidence: 1
---
# Summary

The agent updated the project contracts to allow for hierarchical nesting. By adding a parent_id field, projects can now be linked to a parent project via ID or slug.

## Facts
- Modified tui_gateway/contracts/projects_pets.py
- Added parent_id field to ProjectsCreateParams, ProjectsUpdateParams, and other relevant schema structures
- Updated docstrings to explain the new nesting functionality via parent_id
- The number of parent_id occurrences in the file is now 6

## Concepts
- hierarchical data structures
- data contracts
- nesting
- parent-child relationship

## Files
- `tui_gateway/contracts/projects_pets.py`

_Importance: 7 · Confidence: 1_
