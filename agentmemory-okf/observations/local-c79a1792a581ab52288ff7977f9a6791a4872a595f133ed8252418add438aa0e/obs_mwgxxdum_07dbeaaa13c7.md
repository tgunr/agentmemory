---
type: CommandRun
title: Git analysis of test removal and project method changes
description: Investigating specific commit eb417a9c89 and impact on project methods
resource: agentmemory://observation/obs_mwgxxdum_07dbeaaa13c7
tags: ["git log analysis", "regression testing", "test parity", "commandrun"]
timestamp: 2026-11-14T21:51:28.604019+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

The user investigated the history of a removed test and identified which recent commits modified critical project-related files. This helps determine if recent feature changes or fixes are related to the test removal or potential regressions in project handling.

## Facts
- Commit 48f512784b removed the source-reading parity test in tests/tui_gateway/test_projects_rpc.py
- The test 'test_projects_without_a_profile_stay_on_the_launch_home' was present in the upstream commit eb417a9c89
- Two commits (ba5f851fc1 and 73bec88bd1) in the current branch modified tui_gateway/methods_projects.py or hermes_cli/projects_db.py

## Concepts
- git log analysis
- regression testing
- test parity

## Files
- `tests/tui_gateway/test_projects_rpc.py`
- `tui_gateway/methods_projects.py`
- `hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
