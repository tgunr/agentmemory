---
type: CommandRun
title: Project hierarchy test failed: unparenting did not clear parent_id
description: Terminal test of hermes_cli.projects_db with parent/child cycle and unparent scenarios
resource: agentmemory://observation/obs_mwurl78d_346987eacf69
tags: ["projects_db", "project hierarchy", "parent_id unparenting", "cycle detection", "hermes_cli", "commandrun"]
timestamp: 2026-11-24T14:02:48.925319+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 7
confidence: 1
---
# Summary

A test of the projects database hierarchy logic validated cycle detection, self-parent rejection, and missing-parent errors, all passing. However, clearing a project's parent via parent_id=None did not take effect, leaving the parent_id unchanged and causing an assertion failure. This points to a bug in update_project or the unparenting path in hermes_cli.projects_db.

## Facts
- Test script removed /tmp/projects.db and ran Python with HERMES_HOME=/tmp importing hermes_cli.projects_db as pdb
- Created parent project p_09a05b4e (folders /tmp/parent) and child p_2e7690c6 (folder /tmp/child) with parent_id p_09a05b4e; to_dict included parent_id correctly
- Cycle detection worked: updating p_09a05b4e with parent_id=p_2e7690c6 raised ValueError "cycle detected: 'p_09a05b4e' is an ancestor of 'p_2e7690c6'"
- Self-parent and missing-parent validation worked: "a project cannot be its own parent" and "parent project not found: p_nonexistent"
- After pdb.update_project(conn, pid2, parent_id=None), proj.parent_id remained p_09a05b4e, so assert proj.parent_id is None failed at line 44; script exited 1
- Command duration 90376 ms; deletion of /tmp/projects.db required root-path approval and was approved by the user

## Concepts
- projects_db
- project hierarchy
- parent_id unparenting
- cycle detection
- hermes_cli

## Files
- `/tmp/projects.db`
- `~/.hermes/hermes-agent`

_Importance: 7 · Confidence: 1_
