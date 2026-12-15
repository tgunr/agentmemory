---
type: Error
title: Tool Execution Error: Invalid Operation Composition
description: Failed attempt to create project content via operations
resource: agentmemory://observation/obs_mwz80dbi_4ba9fe36ff55
tags: ["atomic operations", "transaction rollback", "operation composition", "error"]
timestamp: 2026-11-27T16:53:35.214616+00:00
source: agentmemory
session_id: local-a1c8daa656ac76f7d4002dc0f4c350fa2cc704db0891fa8482711b69ef0eac5c
importance: 5
confidence: 1
---
# Summary

A tool call failed because the operation set attempted to combine a delete operation with other operations. The system enforces that 'delete' operations must be isolated to prevent rollback conflicts.

## Facts
- Error message: "delete must be the SOLE op in its call — it doesn't compose with other ops' rollback."
- The user attempted to use a 'create' action within a multi-operation call containing a 'delete' or conflicting operation.
- The tool input contained a large content block for a new project scaffold 'project-new'.

## Concepts
- atomic operations
- transaction rollback
- operation composition

## Files
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
