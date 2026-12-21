---
type: file_edit
title: Added parent_id as tuple element in projects_db.py
description: Patch applied to hermes_cli/projects_db.py modifying field tuple structure
resource: agentmemory://observation/obs_mwurnsep_4ecd09ba5e46
tags: ["SQL field tuple construction", "parent_id handling", "projects_db.py", "file_edit"]
timestamp: 2026-11-24T14:04:49.681488+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 5
confidence: 1
---
# Summary

A patch was applied to projects_db.py that added parent_id as an explicit second element in the fields tuple, changing it from a 2-element tuple (column name, value) to a 3-element tuple (column name, value, processed value). This likely relates to how parent_id is handled in SQL field construction within the projects database module.

## Facts
- File modified: /Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py
- Old code: fields.append((\"parent_id\", None if parent_id == \"\" else parent_id))
- New code: fields.append((\"parent_id\", parent_id, None if parent_id == \"\" else parent_id))
- Change adds parent_id as a third element in the field definition tuple (was 2 elements)
- Tool: patch, status: ok, lint: ok, duration_ms: 1452
- Task ID: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d

## Concepts
- SQL field tuple construction
- parent_id handling
- projects_db.py

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
