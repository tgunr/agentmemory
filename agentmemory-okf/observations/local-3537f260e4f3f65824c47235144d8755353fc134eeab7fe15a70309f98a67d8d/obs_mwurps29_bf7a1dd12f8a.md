---
type: CommandRun
title: Test project parent/child hierarchy in hermes_cli projects_db
description: Python script validating project relationships, cycle detection, and slug lookup
resource: agentmemory://observation/obs_mwurps29_bf7a1dd12f8a
tags: ["project hierarchy", "cycle detection", "self-parenting prevention", "parent_id", "slug lookup", "commandrun"]
timestamp: 2026-11-24T14:06:22.545979+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 5
confidence: 1
---
# Summary

A terminal command executed a Python test suite against hermes_cli.projects_db to validate hierarchical project relationships. The tests covered parent-child linking, cycle detection, self-parent prevention, missing parent handling, unparenting, re-parenting, list_projects output, and slug-based lookup. All assertions passed, confirming the project hierarchy feature works correctly.

## Facts
- Command ran for 69433ms with exit code 0 and no errors
- Database file /tmp/projects.db was deleted before testing
- Project creation with parent_id, to_dict including parent_id, and get_project by id and slug all verified
- Cycle detection correctly raised ValueError when making an ancestor a child of its descendant
- Self-parenting correctly raised ValueError
- Non-existent parent correctly raised ValueError
- Unparenting via empty string set parent_id to None
- Reparenting to a different parent succeeded and list_projects reflected updated parent_id values
- All tests passed with output: ALL TESTS PASSED

## Concepts
- project hierarchy
- cycle detection
- self-parenting prevention
- parent_id
- slug lookup

## Files
- `/tmp/projects.db`
- `~/.hermes/hermes-agent`
- `hermes_cli/projects_db`

_Importance: 5 · Confidence: 1_
