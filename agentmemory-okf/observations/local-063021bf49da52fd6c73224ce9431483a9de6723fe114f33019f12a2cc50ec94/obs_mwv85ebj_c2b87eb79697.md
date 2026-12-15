---
type: FileRead
title: Examine projects_db.py patch logic
description: Inspecting project field update implementation via sed
resource: agentmemory://observation/obs_mwv85ebj_c2b87eb79697
tags: ["database patch logic", "NULL handling", "Python Optional types", "fileread"]
timestamp: 2026-11-24T21:46:25.087833+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 4
confidence: 1
---
# Summary

The agent used sed to read a specific range of lines in hermes_cli/projects_db.py. This reveals the logic for patching top-level project fields, specifically how NULL values are handled via empty strings versus None.

## Facts
- The patch function handles optional fields: icon, color, board_slug, and parent_id.
- Passing an empty string ("") to icon, color, or board_slug clears the field (NULL).
- Passing None leaves the field untouched.
- parent_id handles re-parenting; empty string unparents; self-parenting/cycles are rejected.

## Concepts
- database patch logic
- NULL handling
- Python Optional types

## Files
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 4 · Confidence: 1_
