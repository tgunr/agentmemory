---
type: CommandRun
title: execute_code blocked in single-query mode
description: Attempted to run hermes kanban show via terminal Python subprocess
resource: agentmemory://observation/obs_muqio8p1_8ffbfc36269c
tags: ["execute_code", "single-query mode", "shell command approval", "hermes CLI", "kanban ticket query", "commandrun"]
timestamp: 2026-10-02T05:22:44.867169+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 4
confidence: 1
---
# Summary

An attempt to execute arbitrary local Python via execute_code was rejected because the session is in single-query mode, which runs without a user present to approve subprocess calls. The code would have queried Hermes kanban ticket t_78016498 in the imgtagplus-fork workspace. No commands ran and no output was produced.

## Facts
- Tool execute_code was invoked with Python importing hermes_tools.terminal
- Code intended to run "hermes kanban show t_78016498 --json" in /Users/davec/Desktop/DXF/imgtagplus-fork
- Execution was blocked because single-query mode runs unattended without user approval for subprocess calls
- Error instructs to use normal tools or set approvals.single_query_mode if intentionally trusted
- No tool calls were made; duration was 0 seconds

## Concepts
- execute_code
- single-query mode
- shell command approval
- hermes CLI
- kanban ticket query

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 4 · Confidence: 1_
