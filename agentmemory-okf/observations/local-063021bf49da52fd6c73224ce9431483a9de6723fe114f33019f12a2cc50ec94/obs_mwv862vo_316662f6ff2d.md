---
type: file_edit
title: Fix docstring escaping in projects_db.py
description: Correcting backslash escaping in documentation strings via shell command
resource: agentmemory://observation/obs_mwv862vo_316662f6ff2d
tags: ["docstring escaping", "string manipulation", "Python docstrings", "file_edit"]
timestamp: 2026-11-24T21:46:56.916738+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 5
confidence: 1
---
# Summary

A command was executed to patch the docstring in projects_db.py to fix incorrect escaping of empty string literals used to clear fields. This ensures the documentation correctly instructs users on how to pass empty strings to set fields to NULL.

## Facts
- Modified hermes_cli/projects_db.py using a python one-liner
- Replaced heavily escaped backslashes (\\\\\\\\\\\"\\\\\\\\\\\"\\\\\\\\\\`) with cleaner versions (\\\"\\\"\\\\\\`) in docstrings
- The fix targets the documentation for clearing icon, color, board_slug, and parent_id fields

## Concepts
- docstring escaping
- string manipulation
- Python docstrings

## Files
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
