---
type: discovery
title: Kanban board database locations and schema
description: Two boards found under ~/.hermes/kanban/boards
resource: agentmemory://observation/obs_mxyjzq0c_b732581848ef
tags: ["kanban database", "sqlite schema", "board storage layout", "discovery"]
timestamp: 2026-12-22T10:20:56.556053+00:00
source: agentmemory
session_id: run_8136b8bef64e4e91adacec24aaa609fe
importance: 4
confidence: 1
---
# Summary

Inspection of kanban storage revealed two board databases under per-board subdirectories, each with an identical schema covering tasks, links, comments, events, runs, attachments, and notification subscriptions.

## Facts
- Board "website" database at /home/davec/.hermes/kanban/boards/website/kanban.db
- Board "develop" database at /home/davec/.hermes/kanban/boards/develop/kanban.db
- Both databases share tables: tasks, task_links, task_comments, sqlite_sequence, task_events, task_runs, task_attachments, kanban_notify_subs
- No databases matched /home/davec/.hermes/kanban/boards/*.db (boards use subdirectories)

## Concepts
- kanban database
- sqlite schema
- board storage layout

## Files
- `/home/davec/.hermes/kanban/boards/website/kanban.db`
- `/home/davec/.hermes/kanban/boards/develop/kanban.db`

_Importance: 4 · Confidence: 1_
