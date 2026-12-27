---
type: CommandRun
title: Inspect kanban boards for tasks
description: Check develop, website, and default boards
resource: agentmemory://observation/obs_mxyjyagq_38d35c59b77b
tags: ["kanban board", "task management", "SQLite", "commandrun"]
timestamp: 2026-12-22T10:19:49.754412+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 3
confidence: 1
---
# Summary

A terminal command queried the kanban boards directory. The develop board contains one ready task about downloading a YouTube music playlist to /Volumes/alpha/media/newmusic. The website board is empty, and the default board only has metadata with no task database.

## Facts
- develop board has 1 task: "Download YouTube music playlist to /Volumes/alpha/media/newmusic" with status "ready"
- website board has 0 tasks
- default board has only board.json metadata, no kanban.db present
- Board directory path: /home/davec/.hermes/kanban/boards

## Concepts
- kanban board
- task management
- SQLite

## Files
- `/home/davec/.hermes/kanban/boards/develop/kanban.db`
- `/home/davec/.hermes/kanban/boards/website/kanban.db`
- `/home/davec/.hermes/kanban/boards/default/board.json`

_Importance: 3 · Confidence: 1_
