---
type: Error
title: File read error: SKILL.md not found
description: Attempted to read agent memory observer skill definition
resource: agentmemory://observation/obs_msaj4n17_c7036cb2ae33
tags: ["file system error", "missing skill definition", "error"]
timestamp: 2026-08-01T15:31:46.446278+00:00
source: agentmemory
session_id: 20260801_075936_c47c4c
importance: 2
confidence: 0.9
---
# Summary

The agent attempted to read the documentation for the agentmemory_observer skill but encountered a file system error because the file is missing. This prevents access to the specific skill definitions required for the task.

## Facts
- File path /root/.hermes/profiles/cc/skills/agentmemory_observer/SKILL.md does not exist
- Error returned from sed command: No such file or directory

## Concepts
- file system error
- missing skill definition

## Files
- `/root/.hermes/profiles/cc/skills/agentmemory_observer/SKILL.md`

_Importance: 2 · Confidence: 0.9_
