---
type: file_edit
title: Update project column definitions
description: Adding parent_id to _OPTIONAL_PROJECT_COLUMNS in projects_db.py
resource: agentmemory://observation/obs_mwv82h2j_b26c2efc5814
tags: ["database schema", "python constants", "project hierarchy", "file_edit"]
timestamp: 2026-11-24T21:44:08.683026+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 5
confidence: 1
---
# Summary

The file projects_db.py was updated to expand the set of optional project columns. This change adds support for tracking parent relationships via the parent_id field.

## Facts
- Modified _OPTIONAL_PROJECT_COLUMNS to include "parent_id"
- Old columns: "board_slug", "primary_path", "icon", "color"
- New columns: "board_slug", "primary_path", "icon", "color", "parent_id"

## Concepts
- database schema
- python constants
- project hierarchy

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
