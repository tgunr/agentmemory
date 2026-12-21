---
type: CommandRun
title: Explore Hermes kanban directory structure and processes
description: Terminal inspection of ~/.hermes/kanban logs, boards, current symlink, and running processes
resource: agentmemory://observation/obs_mxuczx8j_6254ad5f27b1
tags: ["kanban board", "terminal command inspection", "hermes agent process", "commandrun"]
timestamp: 2026-12-19T11:54:03.907055+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 4
confidence: 1
---
# Summary

A terminal command explored the ~/.hermes/kanban directory to inspect log files, board structure, the current board symlink, and running Hermes processes. The output revealed recent kanban logs, a default board with board.json, a current board reference, and an active Hermes Python agent process, confirming the kanban system is operational.

## Facts
- Command executed on 2026-12-19 at 05:54:03 AM CST (epoch 1797681243), duration 869ms, status ok, no error
- Kanban logs are stored in ~/.hermes/kanban/logs/ as t_*.log files, most recent dated Dec 19 05:35
- Board data resides in ~/.hermes/kanban/boards/ containing a *.db file and a default/ subdirectory
- ~/.hermes/kanban/boards/default/board.json exists (189 bytes, dated Oct 3)
- ~/.hermes/kanban/boards/current exists as a path/symlink entry
- An active Hermes Python process (PID 2874844) runs /home/davec/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3 loading hermes-agent code
- User account is davec

## Concepts
- kanban board
- terminal command inspection
- hermes agent process

## Files
- `~/.hermes/kanban/logs/`
- `~/.hermes/kanban/boards/default/board.json`
- `~/.hermes/kanban/boards/current`

_Importance: 4 · Confidence: 1_
