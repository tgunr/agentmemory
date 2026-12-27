---
type: FileRead
title: Read Hermes config.yaml (lines 1-60)
description: Partial read of agent configuration; file is 1359 lines total
resource: agentmemory://observation/obs_mx7fvajy_272e90d6c11b
tags: ["Hermes config", "YAML configuration", "fileread"]
timestamp: 2026-12-03T10:55:44.686016+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 2
confidence: 1
---
# Summary

Read the first 60 lines of the Hermes configuration file. Captured agent behavior settings, approval policy, and auxiliary model provider assignments. The file is large (1359 lines) and the read was truncated, so more sections remain unread.

## Facts
- File path: /Users/davec/.hermes/config.yaml
- Config version: 54
- Agent settings: max_turns 100, reasoning_effort medium, clarify_timeout 600, api_max_retries 3, verbose false
- Approvals: cron_mode deny, mode smart, timeout 600
- Auxiliary providers mostly use kilocode (approval, compression, kanban_decomposer)
- File truncated at 60/1359 lines; continue with offset=61

## Concepts
- Hermes config
- YAML configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
