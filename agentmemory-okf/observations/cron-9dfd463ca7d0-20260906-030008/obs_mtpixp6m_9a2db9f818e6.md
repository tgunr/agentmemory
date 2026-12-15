---
type: Error
title: Terminal command execution failed
description: Incorrect argument type for notify flag
resource: agentmemory://observation/obs_mtpixp6m_9a2db9f818e6
tags: ["command line arguments", "boolean type mismatch", "bash scripting", "error"]
timestamp: 2026-09-06T08:02:37.627245+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260906_030008
importance: 3
confidence: 1
---
# Summary

The attempt to run a background shell script failed because the 'notify' parameter was passed as a string "True" instead of a boolean true. The terminal tool requires strict boolean or list types for the notification configuration.

## Facts
- Command attempted: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Input provided: "notify": "True"
- Error message: notify must be true/false (notify on exit) or a list of strings (notify on output pattern match).

## Concepts
- command line arguments
- boolean type mismatch
- bash scripting

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 3 · Confidence: 1_
