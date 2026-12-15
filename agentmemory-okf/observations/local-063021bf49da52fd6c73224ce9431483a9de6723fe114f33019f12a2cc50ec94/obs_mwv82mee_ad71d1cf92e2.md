---
type: CommandRun
title: Search project hierarchy implementation
description: grep for parent_id and project references in projects_db.py
resource: agentmemory://observation/obs_mwv82mee_ad71d1cf92e2
tags: ["hierarchical data model", "cycle detection", "foreign key constraints", "adjacency list pattern", "commandrun"]
timestamp: 2026-11-24T21:44:15.590905+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 5
confidence: 1
---
# Summary

The user searched for the implementation details of the project hierarchy in hermes_cli/projects_db.py. This reveals how parent-child relationships are stored, validated for cycles, and retrieved.

## Facts
- The projects table uses parent_id (TEXT) referencing projects(id)
- The _OPTIONAL_PROJECT_COLUMNS tuple includes 'parent_id'
- Logic exists to prevent self-parenting and detect cycles via _ancestor_ids
- Unparenting is achieved by passing an empty string to parent_id

## Concepts
- hierarchical data model
- cycle detection
- foreign key constraints
- adjacency list pattern

## Files
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
