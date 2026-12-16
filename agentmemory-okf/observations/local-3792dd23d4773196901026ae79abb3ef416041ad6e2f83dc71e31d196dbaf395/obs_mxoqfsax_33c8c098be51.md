---
type: discovery
title: Search for background process management tools
description: Searching for tools to poll or manage background processes
resource: agentmemory://observation/obs_mxoqfsax_33c8c098be51
tags: ["process management", "background processes", "polling", "cron jobs", "terminal plugin", "discovery"]
timestamp: 2026-12-15T13:23:41.961424+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 4
confidence: 1
---
# Summary

The agent searched for tools capable of managing background processes. It discovered 'process_manage' for interacting with terminal processes (polling, waiting, killing) and 'cronjob_manage' for scheduling recurring or one-off tasks.

## Facts
- Found 'process_manage' tool from the 'terminal' plugin
- 'process_manage' supports actions: poll (status + new output), log (full paged output), wait (block until exit), write, submit, close, kill, and handoff
- Found 'cronjob_manage' tool from the 'cronjob' plugin for scheduling tasks
- Background jobs via 'cronjob_manage' return a handle immediately; do not poll or wait for them

## Concepts
- process management
- background processes
- polling
- cron jobs
- terminal plugin

_Importance: 4 · Confidence: 1_
