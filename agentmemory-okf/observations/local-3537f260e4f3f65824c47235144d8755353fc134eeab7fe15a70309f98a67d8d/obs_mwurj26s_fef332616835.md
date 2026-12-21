---
type: CommandRun
title: hermes projects_db parent/child test failed on duplicate folder
description: Integration test of projects_db parent/child semantics aborted at first create_project call
resource: agentmemory://observation/obs_mwurj26s_fef332616835
tags: ["projects_db", "parent-child hierarchy", "cycle detection", "folder uniqueness constraint", "duplicate folder guard", "SQLite", "commandrun"]
timestamp: 2026-11-24T14:01:09.076644+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 3
confidence: 1
---
# Summary

The agent ran an integration test of project parent-child semantics in the hermes projects_db module, but it aborted before any assertions ran because /tmp/parent was already claimed by an existing project 'parent-project' (p_452ed802) in the copied database. This shows the duplicate-folder guard is active and the test fixtures need unique folders or a clean database to proceed.

## Facts
- Test script exercises hermes_cli.projects_db functions create_project, get_project, update_project, list_projects, and to_dict for parent/child relationships, cycle detection, self-parenting, missing parent, unparenting, and re-parenting.
- Test uses a copied database at /tmp/hermes-verify-projects-test2.db, copied from ~/.hermes/projects.db, with HERMES_HOME=/tmp and HERMES_PROJECT_FILE=/tmp/hermes-verify-projects-test2.db.
- Failed on the first call: pdb.create_project(conn, name='Parent Project', folders=['/tmp/parent']) raised ValueError.
- Error message: "folder already belongs to project 'parent-project' (p_452ed802); switch to it instead of creating a duplicate".
- Raised at /Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py line 248 in create_project.
- Exit code 1; duration 1014 ms; no assertions or later test steps executed.

## Concepts
- projects_db
- parent-child hierarchy
- cycle detection
- folder uniqueness constraint
- duplicate folder guard
- SQLite

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`
- `/tmp/hermes-verify-projects-test2.db`

_Importance: 3 · Confidence: 1_
