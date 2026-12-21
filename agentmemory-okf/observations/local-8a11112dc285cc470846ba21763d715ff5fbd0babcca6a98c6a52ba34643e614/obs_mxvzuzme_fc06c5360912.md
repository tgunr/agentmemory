---
type: Error
title: Terminal command error searching Hermes databases
description: post_tool_call hook for failed terminal execution
resource: agentmemory://observation/obs_mxvzuzme_fc06c5360912
tags: ["SQLite database", "terminal command error", "Hermes database", "project slug search", "error"]
timestamp: 2026-12-20T15:21:51.062948+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 3
confidence: 1
---
# Summary

A terminal command intended to inspect Hermes SQLite databases and find a project with slug 'freefall' failed with exit code 1. The command successfully listed multiple .db files under ~/.hermes/ but the sqlite3 lookups returned no results, suggesting the target project does not exist or the sqlite3 tool/query failed.

## Facts
- Command exited with code 1; status is error, is_error true
- Command listed ~/.hermes/*.db files and queried SQLite for project slugs matching 'freefall'
- Databases found: kanban.db, projects.db, state.db, sessions.db, shared-state.db, verification_evidence.db, and profile variants under ~/.hermes/profiles/develop/
- sqlite3 queries ran against projects.db and state.db but returned no matching rows for slug 'freefall'
- Duration was 484ms; task_id local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614

## Concepts
- SQLite database
- terminal command error
- Hermes database
- project slug search

## Files
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/.hermes/profiles/develop/projects.db`
- `/Users/davec/.hermes/profiles/develop/state.db`
- `/Users/davec/.hermes/kanban.db`
- `/Users/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
