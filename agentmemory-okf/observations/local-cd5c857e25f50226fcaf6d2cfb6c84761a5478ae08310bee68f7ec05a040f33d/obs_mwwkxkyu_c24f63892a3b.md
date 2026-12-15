---
type: FileRead
title: Inspect projects_pets.py and project_tree.py
description: Analyzing project and pet contract definitions
resource: agentmemory://observation/obs_mwwkxkyu_c24f63892a3b
tags: ["Pydantic models", "profile-scoped methods", "camelCase wire protocol", "per-profile workspaces", "multi-folder workspaces", "fileread"]
timestamp: 2026-11-25T20:32:01.638908+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The agent inspected the contracts for projects and pets to understand the data structures and method signatures. This reveals the distinction between the snake_case Python models and the camelCase wire protocol used for the pet mascot system.

## Facts
- projects_pets.py defines Pydantic models for per-profile workspaces: ProjectFolder, ProjectInfo, and ProjectsPayload.
- The "projects" namespace handles multi-folder workspaces, repo discovery, and sidebar trees.
- The "pet" namespace handles pet mascots (gallery, sprites, etc.) and uses camelCase for wire keys (e.g., displayName, spritesheetBase64).
- Methods are profile-scoped, relying on projectParams or petRpc wrappers to inject the active profile context.
- ProjectInfo contains metadata including id, slug, name, description, icon, color, and a list of ProjectFolder objects.

## Concepts
- Pydantic models
- profile-scoped methods
- camelCase wire protocol
- per-profile workspaces
- multi-folder workspaces

## Files
- `tui_gateway/contracts/projects_pets.py`
- `tui_gateway/project_tree.py`

_Importance: 5 · Confidence: 1_
