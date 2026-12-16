---
type: discovery
title: Search for process management tools
description: Querying available tools for background process control
resource: agentmemory://observation/obs_mxooautr_6bf4d9aed4d7
tags: ["process management", "background processes", "terminal control", "discovery"]
timestamp: 2026-12-15T12:23:52.719497+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 4
confidence: 1
---
# Summary

The agent searched for ways to manage and kill background sessions. The search successfully identified the 'process_manage' tool in the terminal plugin, which provides comprehensive control over terminal processes including polling, waiting, and termination.

## Facts
- Found tool: process_manage
- process_manage source: terminal plugin
- Supports actions: poll, log, wait, write, submit, close, kill, and handoff
- background=true parameter allows managing background processes
- Completed results are retrievable for up to 7 days via session_id

## Concepts
- process management
- background processes
- terminal control

_Importance: 4 · Confidence: 1_
