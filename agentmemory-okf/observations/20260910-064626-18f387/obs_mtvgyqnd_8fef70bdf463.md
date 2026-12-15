---
type: Error
title: Terminal command error: Invalid notify parameter
description: Attempted to use notify flag on a foreground command
resource: agentmemory://observation/obs_mtvgyqnd_8fef70bdf463
tags: ["terminal command execution", "foreground vs background processes", "error"]
timestamp: 2026-09-10T11:54:04.003893+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 2
confidence: 0.9
---
# Summary

The attempt to run a terminal command with the notify flag failed because the command was executed in the foreground. To use notifications, the command must be configured to run in the background.

## Facts
- Command: echo "Rehomeing Y axis - this will move the Y axis to the start position"
- Error: notify only applies to background commands

## Concepts
- terminal command execution
- foreground vs background processes

_Importance: 2 · Confidence: 0.9_
