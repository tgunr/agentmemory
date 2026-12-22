---
type: CommandRun
title: Merge conflict markers found in config_defaults.py
description: Conflict over auxiliary.compression.context_length registration
resource: agentmemory://observation/obs_mwgxuxos_96eab4d0156d
tags: ["Git merge conflict", "config_defaults.py", "auxiliary.compression.context_length", "commandrun"]
timestamp: 2026-11-14T21:49:34.345478+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 6
confidence: 1
---
# Summary

A terminal grep revealed unresolved Git merge conflict markers in hermes_cli/config_defaults.py spanning lines 747-764. The conflict centers on the auxiliary.compression configuration entry, where commit 15578ef21 registers the context_length parameter and adds explanatory comments about its use as the summariser's window. The HEAD version lacks this parameter, requiring manual resolution to integrate the new context_length support.

## Facts
- Unresolved merge conflict markers found at lines 747-764 in hermes_cli/config_defaults.py
- Conflict is between HEAD and commit 15578ef21 (chore(config): register auxiliary.compression.context_length)
- HEAD version uses _aux(120, no_progress_timeout=None) for compression
- Incoming version adds context_length=None parameter and documentation comments
- Comments explain agent_init reads auxiliary.compression.context_length as the summariser's window when endpoint cannot report it
- The conflict block is inside the auxiliary config section alongside skills_hub, approval, review, mcp, and title_generation entries

## Concepts
- Git merge conflict
- config_defaults.py
- auxiliary.compression.context_length

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 6 · Confidence: 1_
