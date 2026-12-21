---
type: FileRead
title: Read Hermes config quick_commands section
description: /Users/davec/.hermes/config.yaml lines 621-710
resource: agentmemory://observation/obs_mta037lg_b9e1ab2f3150
tags: ["YAML configuration", "quick commands", "Hermes CLI shortcuts", "config.yaml", "fileread"]
timestamp: 2026-08-26T11:18:29.425995+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 2
confidence: 1
---
# Summary

The agent read the quick_commands and adjacent sections of the Hermes configuration file. This reveals the user's custom CLI shortcuts and execution pipeline commands, along with security, cron, and kanban settings. The read was truncated at line 710 of 1161.

## Facts
- Tool: read_file on /Users/davec/.hermes/config.yaml with limit 90 offset 621
- File has 1161 total lines, 27935 bytes, read was truncated
- quick_commands section defines 15 exec commands: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, project-detect, action, am, llamacpp-swap, tq14, tq27, reset
- hooks_auto_accept is false; security section includes redact_secrets true and tirith_enabled true
- cron.provider is empty; kanban.dispatch_in_gateway is true with 60s interval
- Hint suggests continuing read at offset=711

## Concepts
- YAML configuration
- quick commands
- Hermes CLI shortcuts
- config.yaml

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
