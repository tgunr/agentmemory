---
type: Search
title: Search for projects_db references in test files
description: Searched tests directory for 'projects_db' pattern, found 10 matches across 5 files
resource: agentmemory://observation/obs_mwurpwxs_bb99b0a05d5e
tags: ["projects_db module", "per-profile Projects store", "test file imports", "search"]
timestamp: 2026-11-24T14:06:28.864823+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 4
confidence: 1
---
# Summary

A search_files tool call searched the hermes-agent tests directory for references to 'projects_db', returning 10 matches across 5 test files. The results show the projects_db module from hermes_cli is widely used in tests for project store functionality, including connection management, project creation, and per-profile database testing.

## Facts
- Tool: search_files, pattern: projects_db, path: /Users/davec/.hermes/hermes-agent/tests, limit: 10
- Total count: 10 matches across 5 test files
- Files matched: test_projects_db.py, test_profiles_sidebar_scope.py, test_journal_mode_config.py, test_projects_command.py, test_kanban_board_project.py
- test_projects_db.py imports hermes_cli.projects_db as pdb
- test_profiles_sidebar_scope.py uses projects_db.connect_closing and create_project
- test_journal_mode_config.py uses projects_db.connect
- test_projects_command.py and test_kanban_board_project.py import projects_db as pdb
- Search completed successfully (status: ok, no error)

## Concepts
- projects_db module
- per-profile Projects store
- test file imports

## Files
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_projects_db.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_profiles_sidebar_scope.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_state/test_journal_mode_config.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_projects_command.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_kanban_board_project.py`

_Importance: 4 · Confidence: 1_
