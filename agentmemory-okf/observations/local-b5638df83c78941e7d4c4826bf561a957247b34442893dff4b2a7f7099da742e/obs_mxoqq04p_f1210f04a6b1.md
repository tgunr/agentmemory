---
type: CommandRun
title: Inspect agent memory directory
description: Checking contents and size of /tmp/am-scrub/agentmemory
resource: agentmemory://observation/obs_mxoqq04p_f1210f04a6b1
tags: ["disk usage", "agent memory", "file system inspection", "commandrun"]
timestamp: 2026-12-15T13:31:38.665593+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 3
confidence: 1
---
# Summary

The user executed a command to list the first three files and calculate the total disk usage of the agent memory directory. This reveals the current scale of stored memory data and the primary documentation files present.

## Facts
- Directory contains AGENTS.md, CHANGELOG.md, and CODE_OF_CONDUCT.md
- Total directory size is 135M
- Path: /tmp/am-scrub/agentmemory

## Concepts
- disk usage
- agent memory
- file system inspection

## Files
- `/tmp/am-scrub/agentmemory/AGENTS.md`
- `/tmp/am-scrub/agentmemory/CHANGELOG.md`
- `/tmp/am-scrub/agentmemory/CODE_OF_CONDUCT.md`

_Importance: 3 · Confidence: 1_
