---
type: CommandRun
title: List kanban task attachment directories
description: Inspected /home/davec/.hermes/kanban/attachments/ and four task folders
resource: agentmemory://observation/obs_mxyjxhe7_cff8356a5218
tags: ["kanban attachments", "task storage layout", "commandrun"]
timestamp: 2026-12-22T10:19:12.079775+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 2
confidence: 1
---
# Summary

A directory listing enumerated the kanban attachment store, which holds one subdirectory per task (~65 total), and attempted to list four specific task attachment folders. The output was truncated before those folder contents could be captured.

## Facts
- Attachments root contains ~65 per-task subdirectories named t_<id>
- Command targeted folders t_68d87b6d, t_025d5325, t_73196033, and t_910c8483
- Command completed successfully with no error
- Output was truncated; contents of the four specific folders are not fully visible

## Concepts
- kanban attachments
- task storage layout

## Files
- `/home/davec/.hermes/kanban/attachments/`

_Importance: 2 · Confidence: 1_
