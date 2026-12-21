---
type: CommandRun
title: SQLite schema queries fail on missing columns
description: Explored ~/.hermes/projects.db for project p_b4b1cb2e; two of three queries errored
resource: agentmemory://observation/obs_mvxqdt0k_eaf44c266f70
tags: ["SQLite database schema", "hermes projects database", "database introspection", "commandrun"]
timestamp: 2026-11-01T11:12:40.480280+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 3
confidence: 1
---
# Summary

A terminal command ran three SQLite queries against ~/.hermes/projects.db to inspect project p_b4b1cb2e. The queries against project_folders and project_meta failed because the referenced columns (position, project_id) do not exist in those tables. The query against the projects table succeeded, confirming the project exists as "Home" with archived=0. This indicates a schema mismatch between expected and actual table structures.

## Facts
- Query on project_folders requested column 'position' which does not exist
- Query on project_meta requested column 'project_id' which does not exist
- Query on projects table succeeded: id='p_b4b1cb2e', name='Home', archived=0
- Database path: ~/.hermes/projects.db
- All commands exited with code 0 despite SQL prepare errors

## Concepts
- SQLite database schema
- hermes projects database
- database introspection

## Files
- `~/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
