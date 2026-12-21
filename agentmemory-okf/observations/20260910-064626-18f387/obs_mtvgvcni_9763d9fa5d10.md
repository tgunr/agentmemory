---
type: Error
title: Terminal notify parameter error for foreground command
description: Attempt to kill background job %1 with notify=true failed validation
resource: agentmemory://observation/obs_mtvgvcni_9763d9fa5d10
tags: ["terminal command execution", "background processes", "job control kill", "notify parameter", "error"]
timestamp: 2026-09-10T11:51:25.899472+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 2
confidence: 1
---
# Summary

A terminal command intended to kill background job %1 and sleep was run in the foreground with notify enabled. The tool rejected the call because notify is invalid for foreground commands, so the command did not execute through that call.

## Facts
- Command executed: kill %1 2>/dev/null; sleep 3
- The tool call included notify=true
- Error states notify only applies to background commands
- Foreground command results return directly
- Fix options: drop notify or run the command with background=true and notify

## Concepts
- terminal command execution
- background processes
- job control kill
- notify parameter

_Importance: 2 · Confidence: 1_
