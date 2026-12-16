---
type: CommandRun
title: Inspect Hermes quick_commands keys
description: Retrieving available quick commands across different profiles
resource: agentmemory://observation/obs_mta0jzw5_4c7ba6fcf54b
tags: ["CLI configuration", "quick_commands", "profile management", "hermes config", "commandrun"]
timestamp: 2026-08-26T11:31:32.594110+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 3
confidence: 1
---
# Summary

The user executed a series of hermes config commands to audit the available quick_commands across global, default, and systems profiles. This helps identify specialized commands like 'tq-stop' available only in the systems profile.

## Facts
- Global quick_commands include: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, project-detect, action, am, llamacpp-swap, tq14, tq27, reset, tq08
- The 'default' profile contains the same keys as the global configuration
- The 'systems' profile includes all global keys plus 'tq-stop'

## Concepts
- CLI configuration
- quick_commands
- profile management
- hermes config

_Importance: 3 · Confidence: 1_
