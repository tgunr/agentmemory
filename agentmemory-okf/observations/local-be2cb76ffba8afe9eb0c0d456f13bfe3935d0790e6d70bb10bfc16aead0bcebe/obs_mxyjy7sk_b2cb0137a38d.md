---
type: CommandRun
title: Inspect kanban DB and non-done tasks
description: Shell listing succeeded but sqlite3 query exited 1
resource: agentmemory://observation/obs_mxyjy7sk_b2cb0137a38d
tags: ["Kanban task database", "SQLite query failure", "commandrun"]
timestamp: 2026-12-22T10:19:46.292756+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

A shell command listed the kanban database and directory layout, then attempted to query tasks with status not in done/archived. The listing succeeded, but the sqlite3 invocation failed with exit code 1, producing no task rows. Likely sqlite3 is unavailable or the query/schema differs; needs follow-up.

## Facts
- File /home/davec/.hermes/kanban.db exists (1298432 bytes, dated Dec 20 11:14)
- Lock files present: /home/davec/.hermes/kanban.db.dispatch.lock and /home/davec/.hermes/kanban.db.init.lock (both empty, Jul 2)
- Directory /home/davec/.hermes/kanban/ contains attachments, boards, logs, workspaces subdirs
- sqlite3 query for non-done/archived tasks returned no results and exited 1

## Concepts
- Kanban task database
- SQLite query failure

## Files
- `/home/davec/.hermes/kanban.db`

_Importance: 3 · Confidence: 1_
