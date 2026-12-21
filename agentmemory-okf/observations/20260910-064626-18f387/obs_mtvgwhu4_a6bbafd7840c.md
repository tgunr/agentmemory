---
type: Error
title: Terminal notify parameter rejected on foreground command
description: A foreground terminal call failed because notify was set without background execution
resource: agentmemory://observation/obs_mtvgwhu4_a6bbafd7840c
tags: ["terminal tool", "notify parameter", "background commands", "shell command execution", "Y-axis rehome", "error"]
timestamp: 2026-09-10T11:52:19.270507+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 2
confidence: 1
---
# Summary

A terminal command intended to print a Y-axis rehome message was requested in the foreground with notify enabled. The tool rejected the request due to invalid notification usage, so no command output was produced. This is a tool parameter issue rather than a shell failure.

## Facts
- The terminal command attempted to run a nested shell echo for the message "Rehomeing Y axis - this will move the Y axis to the start position".
- The tool returned an error instead of executing the command because notify was set on a foreground command.
- The error states notify only applies to background commands; either drop notify or run with background=true.

## Concepts
- terminal tool
- notify parameter
- background commands
- shell command execution
- Y-axis rehome

_Importance: 2 · Confidence: 1_
