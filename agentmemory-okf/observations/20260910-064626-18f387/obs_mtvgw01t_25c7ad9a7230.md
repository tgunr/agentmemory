---
type: Error
title: Terminal command failed because notify requires background execution
description: Attempted terminal command with notify set while running in foreground
resource: agentmemory://observation/obs_mtvgw01t_25c7ad9a7230
tags: ["terminal tool", "background commands", "notify parameter", "foreground execution", "error"]
timestamp: 2026-09-10T11:51:56.220517+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 2
confidence: 1
---
# Summary

A terminal command was issued with a notify parameter but not marked background, so the tool rejected it before executing. The error is a parameter/configuration issue rather than command output, and it must be fixed by removing notify or making the command background.

## Facts
- Tool: terminal; command was intended to echo "Rehomeing Y axis - this will move the Y axis to the start position".
- Execution returned an error stating notify only applies to background commands.
- Foreground results are returned directly; to use notify the command must run with background=true and notify set.
- Valid options reported: drop notify, or run terminal(command=..., background=true, notify=...).

## Concepts
- terminal tool
- background commands
- notify parameter
- foreground execution

_Importance: 2 · Confidence: 1_
