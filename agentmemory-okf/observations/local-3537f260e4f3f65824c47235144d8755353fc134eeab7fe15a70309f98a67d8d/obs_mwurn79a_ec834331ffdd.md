---
type: file_edit
title: Updated update_project unparent and NULL-clearing logic
description: Python SQLite project patch function edited old_string to new_string
resource: agentmemory://observation/obs_mwurn79a_ec834331ffdd
tags: ["Python SQLite UPDATE", "parent-child cycle detection", "NULL clearing via empty string", "file_edit"]
timestamp: 2026-11-24T14:04:22.270944+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 5
confidence: 1
---
# Summary

A Python SQLite database function update_project was edited via string replacement. The patch logic for parent_id changed so passing "" unparents the project (stores NULL), cycle detection was added by walking ancestor IDs from the proposed parent, and icon/color/board_slug now convert empty strings to NULL while None leaves values untouched. The function returns False when nothing to change, else whether any row was updated.

## Facts
- Function update_project was edited: old_string replaced with new_string
- parent_id empty string "" now unparents the project by storing NULL
- Cycle detection added: ancestor walk from proposed parent must never reach project_id; self-parenting rejected
- icon, color, board_slug convert empty string to NULL via value or None; None leaves field untouched
- Returns False when no fields to change, otherwise executes UPDATE and returns rowcount greater than 0
- No file path was specified in the tool output

## Concepts
- Python SQLite UPDATE
- parent-child cycle detection
- NULL clearing via empty string

_Importance: 5 · Confidence: 1_
