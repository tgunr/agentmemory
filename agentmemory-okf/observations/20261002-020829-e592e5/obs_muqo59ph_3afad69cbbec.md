---
type: FileRead
title: Hermes config.yaml quick_commands definition
description: Reading Hermes profile configuration with command allowlist and quick commands
resource: agentmemory://observation/obs_muqo59ph_3afad69cbbec
tags: ["YAML configuration", "command allowlist", "quick commands", "Hermes AI agent skills", "fileread"]
timestamp: 2026-10-02T07:55:57.411662+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

Read the first 30 lines of Hermes profile config.yaml showing quick_commands configuration for an autonomous AI agent system. The config maps command names to Python script executions for routing, classification, optimization, session management, and project operations. The file is larger (372 lines) and was truncated, requiring offset to read further.

## Facts
- File path: /Users/davec/.hermes/profiles/default/config.yaml
- Total file size: 372 lines, 11858 bytes
- Command allowlist includes shell command via -c/-lc flag
- Quick commands defined: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats
- Commands use python3 scripts under ~/sources/hermes-knowledge/skills/
- File was truncated at line 30 of 372

## Concepts
- YAML configuration
- command allowlist
- quick commands
- Hermes AI agent skills

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
