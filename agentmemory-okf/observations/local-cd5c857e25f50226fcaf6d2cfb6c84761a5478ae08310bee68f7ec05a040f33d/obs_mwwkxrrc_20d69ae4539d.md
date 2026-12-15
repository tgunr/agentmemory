---
type: CommandRun
title: Inspect Project Tree Data Models and Implementation
description: Examining Pydantic schemas and tree construction logic in tui_gateway
resource: agentmemory://observation/obs_mwwkxrrc_20d69ae4539d
tags: ["Pydantic ConfigDict", "Data Transfer Object (DTO)", "Project Tree Schema", "Strict parameter validation", "commandrun"]
timestamp: 2026-11-25T20:32:10.440709+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The agent inspected the Pydantic models defining the project tree hierarchy and the underlying implementation of node construction. This reveals the distinction between strict parameter validation (extra="forbid") and flexible result models (extra="allow").

## Facts
- ProjectTreeLane, ProjectTreeRepo, ProjectTreeNode, and ProjectsTreeResult are defined as Result models.
- ProjectsTreeParams uses ProfileParams and includes preview/session limits.
- Base models in base.py use ConfigDict(extra="forbid") for Params to catch client bugs via 4000 errors.
- Result models in base.py are configured with extra="allow" (implied by the grep context).
- _project_node in project_tree.py is a helper function that constructs the node dictionary for the tree structure.

## Concepts
- Pydantic ConfigDict
- Data Transfer Object (DTO)
- Project Tree Schema
- Strict parameter validation

## Files
- `tui_gateway/contracts/projects_pets.py`
- `tui_gateway/contracts/base.py`
- `tui_gateway/project_tree.py`

_Importance: 5 · Confidence: 1_
