---
type: Error
title: Parent project hierarchy test failed with assertion error
description: Terminal test of hermes_cli.projects_db parent, cycle, and unparent logic exited 1
resource: agentmemory://observation/obs_mwurh1ra_afa76d56807b
tags: ["projects_db parent-child hierarchy", "cycle detection", "update_project parent_id clearing", "Python sqlite project persistence", "error"]
timestamp: 2026-11-24T13:59:35.206301+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 6
confidence: 1
---
# Summary

A terminal test of project parent-child relationships exposed gaps in cycle detection and unparenting: an ancestor cycle was allowed and setting parent_id to None did not clear the stored parent. The failure occurred before re-parenting tests, making the command exit nonzero.

## Facts
- Test used HERMES_HOME=/tmp and HERMES_PROJECT_FILE=/tmp/hermes-verify-projects-test.db with hermes_cli.projects_db.
- Created parent project p_452ed802 and child p_ed933c96; get_project for the child returned parent_id p_452ed802 correctly.
- Cycle detection failed: updating p_452ed802 parent_id to p_ed933c96 did not raise ValueError.
- Self-parenting was rejected with ValueError: a project cannot be its own parent.
- Missing parent was rejected with ValueError: parent project not found: p_nonexistent.
- Setting child p_ed933c96 parent_id to None did not clear the field; get_project still returned parent_id p_452ed802 and assertion proj.parent_id is None failed at line 44.
- Command exited 1 after AssertionError, so re-parenting and later checks were not reached.

## Concepts
- projects_db parent-child hierarchy
- cycle detection
- update_project parent_id clearing
- Python sqlite project persistence

## Files
- `/tmp/hermes-verify-projects-test.db`

_Importance: 6 · Confidence: 1_
