---
type: file_edit
title: Add empty parent_id clearing to project update
description: Patch in projects_db.py update logic
resource: agentmemory://observation/obs_mwurluy1_0550b0eb68e1
tags: ["project parent hierarchy", "parent_id clearing", "cycle detection", "SQL update fields", "Python ValueError validation", "file_edit"]
timestamp: 2026-11-24T14:03:19.657125+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 5
confidence: 1
---
# Summary

A patch to projects_db.py updated project update logic so an empty parent_id string clears the parent. Non-empty parent_id values still validate existence, reject self-parenting, and reject cycles using _ancestor_ids before being added to the update fields. The edit succeeded and lint reported ok.

## Facts
- patch tool call on /Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py succeeded with lint status ok.
- When parent_id is not None and equals an empty string, the new code appends ('parent_id', None, None) to fields, representing a NULL clear of the parent.
- For non-empty parent_id, the code calls get_project(conn, parent_id) and raises ValueError if the parent project is not found.
- For non-empty parent_id, the code raises ValueError if parent_id equals project_id to prevent self-parenting.
- For non-empty parent_id, the code calls _ancestor_ids(conn, parent_id) and raises ValueError if project_id is in the ancestors, preventing cycles.
- For non-empty parent_id, after validation the code appends ('parent_id', parent_id, parent_id) to fields.

## Concepts
- project parent hierarchy
- parent_id clearing
- cycle detection
- SQL update fields
- Python ValueError validation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
