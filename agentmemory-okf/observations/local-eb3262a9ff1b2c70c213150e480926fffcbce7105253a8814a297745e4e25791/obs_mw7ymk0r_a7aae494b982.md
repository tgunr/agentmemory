---
type: discovery
title: Search for process management tools
description: Searching for tools to manage background processes
resource: agentmemory://observation/obs_mw7ymk0r_a7aae494b982
tags: ["process management", "background processes", "terminal automation", "polling", "discovery"]
timestamp: 2026-11-08T15:01:07.412210+00:00
source: agentmemory
session_id: local-eb3262a9ff1b2c70c213150e480926fffcbce7105253a8814a297745e4e25791
importance: 4
confidence: 1
---
# Summary

The agent searched for ways to manage, poll, and wait on background processes. It discovered `process_manage`, which provides granular control over terminal processes, including asynchronous polling and output retrieval.

## Facts
- Found tool `process_manage` from the `terminal` plugin.
- `process_manage` supports poll, wait, write, submit, close, and kill actions.
- `process_manage` allows running processes in the background (`background=true`).
- `process_manage` results are retrievable via `session_id` for up to 7 days.
- Found `mcp__desktop_commander__start_process` which starts terminal processes on macOS.

## Concepts
- process management
- background processes
- terminal automation
- polling

_Importance: 4 · Confidence: 1_
