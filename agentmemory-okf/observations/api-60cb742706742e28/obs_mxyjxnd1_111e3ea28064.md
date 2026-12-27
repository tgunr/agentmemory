---
type: CommandRun
title: Listed Kanban workspace directory
description: Terminal command inspected /home/davec/.hermes/kanban/ contents
resource: agentmemory://observation/obs_mxyjxnd1_111e3ea28064
tags: ["terminal command", "filesystem directory listing", "Kanban workspace layout", "commandrun"]
timestamp: 2026-12-22T10:19:19.813876+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 2
confidence: 1
---
# Summary

A terminal command listed the contents of /home/davec/.hermes/kanban/ to inspect the local Kanban workspace layout. The output showed several top-level directories and a dispatcher lock file. The command finished successfully with exit code 0.

## Facts
- Command executed: ls -la /home/davec/.hermes/kanban/ | head -20
- Command completed successfully with exit_code 0 and no error message
- The kanban directory contains attachments, boards, logs, workspaces, scratch-am-migrate-20261219, and a hidden .dispatcher.lock file
- The listing reports total 92 and shows parent/child directory entries owned by davec

## Concepts
- terminal command
- filesystem directory listing
- Kanban workspace layout

## Files
- `/home/davec/.hermes/kanban/`

_Importance: 2 · Confidence: 1_
