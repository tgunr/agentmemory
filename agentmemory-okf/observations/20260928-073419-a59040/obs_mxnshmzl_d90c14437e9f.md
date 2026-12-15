---
type: CommandRun
title: Search for cwd field usage
description: grep command execution to find references to 'field=cwd'
resource: agentmemory://observation/obs_mxnshmzl_d90c14437e9f
tags: ["grep search", "cwd parameter", "session migration", "commandrun"]
timestamp: 2026-12-14T21:33:21.441447+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The agent executed a grep command to identify where the 'field=cwd' parameter is used in the codebase. It discovered a specific instance in a session local migration file related to container workspace issues.

## Facts
- The command searched for "field=cwd" within the /Users/davec/.hermes/hermes-agent directory.
- Found one relevant match in /Users/davec/.hermes/hermes-agent/gateway/session_local_migration.py at line 72.
- The match context involves an error message: "container-only ``/workspace`` made the row impossible to open (``invalid_params field=cwd``".

## Concepts
- grep search
- cwd parameter
- session migration

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/session_local_migration.py`

_Importance: 4 · Confidence: 1_
