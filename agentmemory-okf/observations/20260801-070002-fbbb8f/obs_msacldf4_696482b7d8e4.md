---
type: FileRead
title: Read project CRUD handlers in tui_gateway server.py
description: Lines 10860-10899 of /Users/davec/.hermes/hermes-agent/tui_gateway/server.py (offset 10860)
resource: agentmemory://observation/obs_msacldf4_696482b7d8e4
tags: ["TUI gateway", "project CRUD API", "JSON-RPC handler", "Python", "fileread"]
timestamp: 2026-08-01T12:28:49.837711+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 4
confidence: 1
---
# Summary

Read a slice of the TUI gateway server containing project management JSON-RPC handlers: update project metadata, add folders, and set active project. The handlers use a pdb data access layer and return project dicts wrapped in _ok responses, showing the project CRUD API surface.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/server.py, total 13527 lines, 554711 bytes
- Projects.update handler updates name, description, icon, color, board_slug via pdb.update_project
- Projects.add_folder handler adds a folder via pdb.add_folder with path, label, is_primary
- A prior handler sets active project via pdb.set_active before returning project dict
- All handlers use @_projects_method decorator and _require_project for authorization/lookup
- Responses wrap project data in _ok(rid, {...}) JSON-RPC style envelopes

## Concepts
- TUI gateway
- project CRUD API
- JSON-RPC handler
- Python

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
