---
type: discovery
title: Kanban infrastructure found in hermes directory
description: Terminal listing and kanban file search in /Users/davec/.hermes
resource: agentmemory://observation/obs_mxyjxeq9_d6bc7a20c9b7
tags: ["kanban", "hermes desktop plugins", "plugin discovery", "discovery"]
timestamp: 2026-12-22T10:19:08.625308+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal command listed the .hermes home directory and searched for kanban-related files, revealing an extensive kanban infrastructure with multiple plugin installations across plugins, desktop-plugins, and plugin-data directories, plus a kanban.db database and associated lock files.

## Facts
- Command executed on user device: ls -la /Users/davec/.hermes plus find for kanban files
- Found /Users/davec/.hermes/kanban.db database file
- Found /Users/davec/.hermes/kanban directory
- Kanban plugins exist in plugins/, desktop-plugins/, and plugin-data/ directories
- Kanban plugins include kanban-empowered, kanban-graph, and reminders-kanban
- Lock files present: kanban.db.dispatch.lock and kanban.db.init.lock

## Concepts
- kanban
- hermes desktop plugins
- plugin discovery

## Files
- `/Users/davec/.hermes/kanban.db`
- `/Users/davec/.hermes/kanban`
- `/Users/davec/.hermes/plugins/kanban-empowered`
- `/Users/davec/.hermes/plugins/kanban-graph`
- `/Users/davec/.hermes/plugins/reminders-kanban`
- `/Users/davec/.hermes/desktop-plugins/kanban-empowered`
- `/Users/davec/.hermes/desktop-plugins/kanban-graph`
- `/Users/davec/.hermes/desktop-plugins/reminders-kanban`

_Importance: 4 · Confidence: 1_
