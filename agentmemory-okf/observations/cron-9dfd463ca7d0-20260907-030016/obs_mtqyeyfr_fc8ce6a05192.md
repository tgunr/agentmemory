---
type: Error
title: Terminal command execution failed
description: Attempted to run mirror-okf.sh with invalid notify parameter
resource: agentmemory://observation/obs_mtqyeyfr_fc8ce6a05192
tags: ["command line arguments", "boolean type error", "shell script execution", "error"]
timestamp: 2026-09-07T08:03:43.189200+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260907_030016
importance: 3
confidence: 1
---
# Summary

The agent attempted to execute a shell script via the terminal tool but failed because the 'notify' argument was passed as a string "True" instead of a boolean true. This prevented the script from running.

## Facts
- Command attempted: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Error: "notify must be true/false (notify on exit) or a list of strings (notify on output pattern match)."
- The input value "True" (string) was rejected in favor of boolean true/false or a list.

## Concepts
- command line arguments
- boolean type error
- shell script execution

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 3 · Confidence: 1_
