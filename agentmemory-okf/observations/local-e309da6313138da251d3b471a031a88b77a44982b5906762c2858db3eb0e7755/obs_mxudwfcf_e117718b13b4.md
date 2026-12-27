---
type: CommandRun
title: hermes kanban board status query
description: Listed kanban boards and retrieved stats for the default board via terminal
resource: agentmemory://observation/obs_mxudwfcf_e117718b13b4
tags: ["kanban board", "hermes CLI", "task tracking statistics", "commandrun"]
timestamp: 2026-12-19T12:19:20.367233+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 3
confidence: 1
---
# Summary

A terminal command queried the hermes kanban CLI to enumerate boards and fetch statistics. The output shows a single "default" board with 83 completed tasks, 6 todo, 5 ready, 4 running, 1 blocked, and 8 archived. The command completed successfully with exit code 0.

## Facts
- Command used hermes kanban CLI to list boards and show stats for each board
- Only one board exists: slug "default", name "Default"
- Board counts: archived=8, blocked=1, done=83, ready=5, running=4, todo=6
- Current board is set to "default"
- Command exited with code 0, no error, duration 10595 ms

## Concepts
- kanban board
- hermes CLI
- task tracking statistics

_Importance: 3 · Confidence: 1_
