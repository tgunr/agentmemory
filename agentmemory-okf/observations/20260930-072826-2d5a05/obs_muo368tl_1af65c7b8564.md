---
type: CommandRun
title: Terminal command rejected due to background operator
description: post_tool_call hook, terminal tool
resource: agentmemory://observation/obs_muo368tl_1af65c7b8564
tags: ["Terminal command execution", "Background process management", "Shell backgrounding operator", "macOS brctl", "commandrun"]
timestamp: 2026-09-30T12:33:18.630642+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 3
confidence: 1
---
# Summary

A terminal command executed via the post_tool_call hook was rejected because it contained the backgrounding operator in a foreground command context. The command intended to list a DXF directory, run brctl monitor briefly, and check for fileprovider/clouddocs/bird processes. The system requires background jobs to be submitted via terminal(background=true) instead.

## Facts
- Command attempted: ls -laO /Users/davec/Desktop/DXF/ | head -25; echo "==="; brctl monitor -c 1 2>/dev/null & sleep 1; kill %1 2>/dev/null; echo "==="; ps aux | grep -iE "fileprovider|clouddocs|bird" | grep -v grep | head -5
- Error: Foreground command uses '&' backgrounding, rejected with exit_code -1
- Required fix: Remove '&' and use terminal(command="<cmd>", background=true) with notify_on_complete=true
- Referenced path: /Users/davec/Desktop/DXF/
- Tools referenced: brctl, ps, grep

## Concepts
- Terminal command execution
- Background process management
- Shell backgrounding operator
- macOS brctl

## Files
- `/Users/davec/Desktop/DXF/`

_Importance: 3 · Confidence: 1_
