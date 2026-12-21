---
type: Error
title: Terminal kill command rejected due to invalid notify usage
description: Foreground terminal command cannot use notify parameter
resource: agentmemory://observation/obs_mtvgvaw9_7c1655398ee7
tags: ["terminal notify parameter", "background commands", "foreground command execution", "kill job %2", "error"]
timestamp: 2026-09-10T11:51:23.619925+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 1
confidence: 1
---
# Summary

An attempt was made to terminate background job %2 and wait three seconds, but the terminal tool rejected the call because notify was passed on a foreground command. As a result, the kill and sleep were not executed; the user should retry with notify removed or with background=true.

## Facts
- Command attempted was: kill %2 2>/dev/null; sleep 3
- The terminal tool returned an error stating notify only applies to background commands
- Foreground results are returned directly, so notify is invalid for them
- Fix options: drop the notify flag, or run the command with background=true and notify set

## Concepts
- terminal notify parameter
- background commands
- foreground command execution
- kill job %2

_Importance: 1 · Confidence: 1_
