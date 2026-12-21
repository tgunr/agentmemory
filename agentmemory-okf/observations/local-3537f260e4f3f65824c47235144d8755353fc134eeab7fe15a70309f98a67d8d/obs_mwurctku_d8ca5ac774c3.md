---
type: Error
title: Edit rejected: escape-drift from backslash-escaped quotes in docstring
description: update_project/parent_id patch failed due to tool-call serialization artifact, not a real file mismatch
resource: agentmemory://observation/obs_mwurctku_d8ca5ac774c3
tags: ["escape drift", "tool-call serialization artifact", "SQLite parameterized UPDATE", "parent_id hierarchy", "cycle detection", "re-parenting validation", "project store", "error"]
timestamp: 2026-11-24T13:56:17.982959+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 4
confidence: 1
---
# Summary

A file edit adding cycle-safe parent_id re-parenting to update_project was blocked by the escape-drift detector because the docstring contained the literal sequence '\\"' instead of '""'. No file content changed, so the same patch must be re-applied after re-reading the file and re-emitting the docstring quotes without backslash escaping. The intended change is otherwise complete: _ancestor_ids walks the parent_id chain to detect cycles, and update_project rejects missing parents, self-parenting and cycles while applying parameterized column updates.

## Facts
- status=error, duration_ms=952; error_message: "Escape-drift detected: old_string and new_string contain the literal sequence '\\"' but the matched region of the file does not."
- The hook advises re-reading the file with read_file and resubmitting old_string/new_string without backslash-escaping '"' characters.
- The intent of the failed edit was to add a helper _ancestor_ids(conn, project_id) -> set[str] that walks the projects.parent_id chain upward to collect ancestor ids, with a defensive break if a parent repeats, to prevent cycles.
- The patch also extended update_project with a parent_id keyword parameter that re-parents a project, rejecting missing parents ("parent project not found"), self-parenting ("a project cannot be its own parent"), and cycles ("cycle detected") where parent_id is in the ancestor set.
- The fields list builds (column, given value, stored value) tuples; icon, color and board_slug use "given or None" so an empty string clears the column to NULL, while None leaves it untouched; parent_id is appended as ("parent_id", parent_id, parent_id); returns False when no fields are provided.
- SQL is assembled as sets = ", ".join(f"{col} = ?" ...), i.e. parameterized UPDATE.
- The literal '\\"' artifacts appear in the docstring phrase ``\"\"`` (intended to be ``""`` describing the clear semantics), which is exactly the pattern the detector flags.
- Only the truncated portion of old_string was shown; tool_call_id call-1a060093-fb7a-4d71-9055-37295437a327, task local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d.

## Concepts
- escape drift
- tool-call serialization artifact
- SQLite parameterized UPDATE
- parent_id hierarchy
- cycle detection
- re-parenting validation
- project store

_Importance: 4 · Confidence: 1_
