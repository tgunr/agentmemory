---
type: CommandRun
title: Hermes agent log and gateway inspection
description: Ran terminal command in ~/.hermes to view logs, gateway PID, and running processes
resource: agentmemory://observation/obs_mxz2ysvj_1ae667bbe54e
tags: ["Hermes CLI plugin capability system", "plugin discovery and enablement", "tools.override denial", "agent logging", "commandrun"]
timestamp: 2026-12-22T19:12:06.319755+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command was run in ~/.hermes to inspect agent logs, gateway PID, and running processes. The logs reveal that most plugins had tool.override capability checks denied, plugin discovery found 72 plugins with 50 enabled, and web-search-plus registered a native provider. A concurrent tool terminal operation timed out after 60.91 seconds.

## Facts
- Command executed in ~/.hermes with duration 10329ms, status ok, no error
- Task ID: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
- Multiple plugin capability_check entries show capability=tools.override decision=deny evidence=not granted for plugins including agentmemory_observer, cua-spaces, hermes-mobile-app-connector, kanban-empowered, kanban-graph, memory-wiki, personal-assistant, reminders-kanban, web-search-plus, whiteboard
- web-search-plus registered native WebSearchProvider
- Plugin discovery complete: 72 found, 50 enabled
- A separate tool terminal returned error after 60.91s (timeout) while processing 41080 items
- API call #76 to model subquadratic/subq-savant-1.5 had 100% cache hit (145408/145824 input tokens)

## Concepts
- Hermes CLI plugin capability system
- plugin discovery and enablement
- tools.override denial
- agent logging

## Files
- `~/.hermes/logs/agent.log`
- `~/.hermes/gateway.pid`
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
