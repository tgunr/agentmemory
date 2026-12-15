---
type: file_edit
title: Update docstrings in projects_db.py
description: Patching board_slug and parent_id documentation
resource: agentmemory://observation/obs_mwv8569t_d1aa05f032fe
tags: ["docstring update", "database schema documentation", "NULL handling", "file_edit"]
timestamp: 2026-11-24T21:46:14.657215+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 4
confidence: 1
---
# Summary

The documentation for the projects database module was updated to explicitly define the behavior of empty strings versus None for board_slug and parent_id fields. This clarifies how to clear or unparent project attributes.

## Facts
- Updated docstring for board_slug to clarify that empty string stores NULL.
- Updated docstring for parent_id to clarify empty string unparents the project.
- The patch used a context_aware strategy due to non-exact string matching.

## Concepts
- docstring update
- database schema documentation
- NULL handling

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 4 · Confidence: 1_
