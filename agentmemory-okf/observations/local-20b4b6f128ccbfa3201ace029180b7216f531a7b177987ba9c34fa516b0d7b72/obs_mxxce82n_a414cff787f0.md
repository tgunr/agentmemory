---
type: CommandRun
title: pa next_action returned zero candidates
description: post_tool_call hook result
resource: agentmemory://observation/obs_mxxce82n_a414cff787f0
tags: ["task queue", "next action", "loops_only", "Hermes Kanban", "commandrun"]
timestamp: 2026-12-21T14:00:30.047269+00:00
source: agentmemory
session_id: local-20b4b6f128ccbfa3201ace029180b7216f531a7b177987ba9c34fa516b0d7b72
importance: 2
confidence: 1
---
# Summary

The pa tool was invoked via a post_tool_call hook to fetch the next action with loops_only enabled. It returned no candidates in 15 ms with a successful status, indicating no pending loop actions were available to execute at that time.

## Facts
- Tool name: pa; operation: next_action; loops_only: true
- Result: candidates empty, count 0, total 0, truncated false
- Duration: 15 ms; status: ok; error_message null
- Owner timezone: UTC; commitment authority: native Hermes Kanban
- Task ID: cron:a9b330e497a5:bbae22f4e2a140f19def2ee6d09a9e67

## Concepts
- task queue
- next action
- loops_only
- Hermes Kanban

_Importance: 2 · Confidence: 1_
