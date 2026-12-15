---
type: discovery
title: Search results for process management tools
description: Searching for tools to manage background processes
resource: agentmemory://observation/obs_mupt3xwl_282e49f65a49
tags: ["process management", "background processes", "polling", "cron jobs", "asynchronous execution", "discovery"]
timestamp: 2026-10-01T17:27:07.363730+00:00
source: agentmemory
session_id: 20261001_122432_0d184a
importance: 5
confidence: 1
---
# Summary

The user searched for process management capabilities. The search identified two primary tools: `process_manage` for interacting with terminal background processes and `cronjob_manage` for handling scheduled jobs.

## Facts
- Found tool `process_manage` for polling, waiting on, or killing background terminal processes.
- `process_manage` supports actions: poll (status + new output), log (full paged output), wait (block until exit/timeout), write, submit, close, and kill.
- Found tool `cronjob_manage` for managing scheduled jobs (create, list, update, pause, resume, remove, run).
- `cronjob_manage` run action executes in the BACKGROUND and returns a handle immediately.

## Concepts
- process management
- background processes
- polling
- cron jobs
- asynchronous execution

_Importance: 5 · Confidence: 1_
