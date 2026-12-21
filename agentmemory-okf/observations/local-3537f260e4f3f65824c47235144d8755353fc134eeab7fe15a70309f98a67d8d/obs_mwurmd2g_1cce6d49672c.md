---
type: FileRead
title: Read projects_db.py: ancestor traversal and project update logic
description: Hermes CLI projects database, lines 286-325 of 561
resource: agentmemory://observation/obs_mwurmd2g_1cce6d49672c
tags: ["SQLite parent-child hierarchy", "cycle detection", "project re-parenting", "fileread"]
timestamp: 2026-11-24T14:03:43.144279+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 4
confidence: 1
---
# Summary

Read a section of the Hermes CLI projects database module showing the _ancestor_ids helper and the update_project function. The code handles hierarchical project relationships via SQLite, including ancestor traversal with cycle prevention and validation for re-parenting operations.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py
- Function _ancestor_ids walks the parent_id chain upward to collect all ancestor project IDs, with cycle detection via the ancestors set
- Function update_project patches top-level project fields; only non-None fields change
- update_project rejects self-parenting (parent_id == project_id) and missing parent projects
- Empty string parent_id clears/unparents the project
- File has 561 total lines; read was truncated at line 325, offset 286

## Concepts
- SQLite parent-child hierarchy
- cycle detection
- project re-parenting

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 4 · Confidence: 1_
