---
type: file_edit
title: Add parent_id support to create_project with cycle guard
description: Extends SQLite project creation for nested/hierarchical projects
resource: agentmemory://observation/obs_mwurc1rg_d7050da52362
tags: ["SQLite schema migration", "hierarchical projects", "parent-child relationship validation", "transaction handling", "project creation", "file_edit"]
timestamp: 2026-11-24T13:55:41.932036+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 7
confidence: 1
---
# Summary

A file edit modifies the create_project function to support hierarchical projects via a parent_id column and validation that the parent exists and is not the project itself. The insert statement and docstring were updated accordingly while preserving existing folder/primary-path normalization and duplicate-path safeguards. This introduces project nesting, a notable data-model change.

## Facts
- create_project gains optional parent_id parameter
- parent_id must reference an existing project via get_project(conn, parent_id), else ValueError("parent project not found: ...")
- Self-parenting rejected with ValueError("a project cannot be its own parent")
- parent_id column added to the INSERT INTO projects statement
- Folder normalization, primary_path defaulting to first folder, and duplicate-path check (allow_duplicate_path) retained
- Inserts use write_txn(conn) transaction wrapper
- Docstring updated to document parent_id semantics and cycle rejection

## Concepts
- SQLite schema migration
- hierarchical projects
- parent-child relationship validation
- transaction handling
- project creation

## Files
- `unknown`

_Importance: 7 · Confidence: 1_
