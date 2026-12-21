---
type: FileRead
title: Read project contract definitions (lines 20-89)
description: Partial read of projects_pets.py, offset=20 limit=70 of 477 lines
resource: agentmemory://observation/obs_mvwclbmm_10403dc809b7
tags: ["Pydantic data contracts", "RPC method definitions", "project management API", "fileread"]
timestamp: 2026-10-31T11:58:50.395305+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 4
confidence: 1
---
# Summary

Read the first portion of a Python contract file defining Pydantic models and RPC method declarations for project management in the Hermes TUI gateway. The models describe project folders, project info with metadata, payload wrappers, and method params for list/get/create operations, including documented error codes 5062 and 5063.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/projects_pets.py
- ProjectFolder model: path (str), label (str|None), is_primary (bool), added_at (int|None)
- ProjectInfo model: id, slug, name, description, icon, color, board_slug, primary_path, archived, created_at, folders (list[ProjectFolder])
- ProjectsPayload model: projects (list[ProjectInfo]), active_id (str|None)
- Method definitions: projects.list, projects.get, projects.create with ProfileParams/ProjectIdParams/ProjectsCreateParams
- Error code 5062: project id resolves to nothing; error code 5063: duplicate primary paths refused
- File is 477 lines total, 15339 bytes; read was truncated, next offset=90

## Concepts
- Pydantic data contracts
- RPC method definitions
- project management API

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/projects_pets.py`

_Importance: 4 · Confidence: 1_
