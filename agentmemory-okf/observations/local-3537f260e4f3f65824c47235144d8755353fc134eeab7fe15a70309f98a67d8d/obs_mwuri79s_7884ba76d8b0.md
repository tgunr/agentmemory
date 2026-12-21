---
type: file_edit
title: Fix project hierarchy cycle detection in projects_db.py
description: Patched parent-child validation before setting a project parent
resource: agentmemory://observation/obs_mwuri79s_7884ba76d8b0
tags: ["project hierarchy", "cycle detection", "ancestor lookup", "parent-child validation", "Python ValueError", "file_edit"]
timestamp: 2026-11-24T14:00:29.008428+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 6
confidence: 1
---
# Summary

A patch corrected project hierarchy cycle detection before setting a parent. It now traverses ancestors of the proposed parent and rejects when the project being updated would be an ancestor, preventing invalid parent links. The tool reported success and lint passed.

## Facts
- Patch tool reported success: true, with lint status ok and no output.
- Modified /Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py in the project parent assignment block.
- Changed cycle check from _ancestor_ids(conn, project_id) plus parent_id in ancestors to _ancestor_ids(conn, parent_id) plus project_id in ancestors.
- Added comment: Reject cycles: walking up from the proposed parent must never reach this project.
- Existing validation raises ValueError if parent is not found, if parent_id equals project_id, or if a cycle is detected, with message '{project_id}' is an ancestor of '{parent_id}'.

## Concepts
- project hierarchy
- cycle detection
- ancestor lookup
- parent-child validation
- Python ValueError

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 6 · Confidence: 1_
