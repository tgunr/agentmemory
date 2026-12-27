---
type: CommandRun
title: List contents of kanban develop and website boards
description: Inspected board metadata and database files for two kanban boards
resource: agentmemory://observation/obs_mxyjzm5a_4c86a6e241ce
tags: ["kanban board", "SQLite database", "board metadata", "commandrun"]
timestamp: 2026-12-22T10:20:51.550875+00:00
source: agentmemory
session_id: run_8136b8bef64e4e91adacec24aaa609fe
importance: 3
confidence: 1
---
# Summary

Inspected the hermes kanban boards directory to review board configuration and database state. The develop board is the more recently active (db updated Dec 22), while the website board's db has not been modified since Dec 20.

## Facts
- Two kanban boards exist: /home/davec/.hermes/kanban/boards/develop and /home/davec/.hermes/kanban/boards/website
- develop board.json: slug "develop", name "Develop", default_workdir "/Users/davec/projects/Develop", project_id "p_aaea2288", project_profile "default", created_at 1797782817, archived false
- Each board directory contains board.json, kanban.db (SQLite, 122880 bytes), dispatch/init lock files, and WAL/shm files
- develop kanban.db last modified Dec 22 04:20; website kanban.db last modified Dec 20 10:08

## Concepts
- kanban board
- SQLite database
- board metadata

## Files
- `/home/davec/.hermes/kanban/boards/develop/board.json`
- `/home/davec/.hermes/kanban/boards/develop/kanban.db`
- `/home/davec/.hermes/kanban/boards/website/board.json`
- `/home/davec/.hermes/kanban/boards/website/kanban.db`

_Importance: 3 · Confidence: 1_
