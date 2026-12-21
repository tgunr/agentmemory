---
type: FileRead
title: Read Hermes config.yaml quick_commands section
description: Lines 620-659 of /Users/davec/.hermes/config.yaml (truncated, 1161 total lines)
resource: agentmemory://observation/obs_mt9ykf4h_ace1da1be507
tags: ["YAML configuration", "quick_commands", "shell command execution", "fileread"]
timestamp: 2026-08-26T10:35:53.102892+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 4
confidence: 1
---
# Summary

Read a portion of the Hermes YAML configuration file showing the quick_commands mapping. The section maps command names to Python script executions across skills directories (autonomous-ai-agents, rare, hermes-workspace-context, productivity/projects). The read was truncated at line 659 of 1161, so additional configuration remains unread.

## Facts
- File path: /Users/davec/.hermes/config.yaml
- Read offset 620, limit 40; total lines 1161, file size 27935 bytes; truncated at line 659
- quick_commands section defines exec-type shell commands routed to Python scripts under ~/.hermes/skills/
- Commands include: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, project-detect
- All commands use type: exec and invoke python3 with script paths and arguments
- Next read should use offset=660 to continue

## Concepts
- YAML configuration
- quick_commands
- shell command execution

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
