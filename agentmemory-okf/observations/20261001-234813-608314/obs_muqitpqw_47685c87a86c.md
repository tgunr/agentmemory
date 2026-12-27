---
type: Error
title: Terminal tool misuse: Python code passed instead of shell command
description: Attempted to check kanban CLI options and worker state
resource: agentmemory://observation/obs_muqitpqw_47685c87a86c
tags: ["tool usage error", "kanban worker state", "error"]
timestamp: 2026-10-02T05:27:00.246196+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 2
confidence: 1
---
# Summary

A terminal tool invocation failed because Python code was passed via the 'code' parameter instead of a shell command. The intended checks (kanban CLI help, process state, task DB rows) were not executed and must be retried using the correct tool or shell command form.

## Facts
- Terminal tool received a 'code' parameter but requires a 'command' (shell) parameter
- Intended checks: hermes kanban --help, ps for PIDs 32563/32564, sqlite3 query on kanban.db for tasks t_78016498 and t_c971f783
- Suggested alternative: use execute_code(code=...) for Python

## Concepts
- tool usage error
- kanban worker state

## Files
- `/Users/davec/.hermes/kanban.db`

_Importance: 2 · Confidence: 1_
