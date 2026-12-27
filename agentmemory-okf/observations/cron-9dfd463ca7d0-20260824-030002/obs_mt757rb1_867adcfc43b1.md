---
type: CommandRun
title: Diagnosed long-running process 44145 with stuck git add -A child
description: ps inspection of process 44145 and its children
resource: agentmemory://observation/obs_mt757rb1_867adcfc43b1
tags: ["git add hung", "process diagnostics", "uninterruptible sleep", "commandrun"]
timestamp: 2026-08-24T11:18:41.147372+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260824_030002
importance: 6
confidence: 1
---
# Summary

Inspected process 44145 to determine why it has been running for over 3 hours. Found a child process running git add -A that has been in uninterruptible sleep (U state) for over 2 hours, likely stuck on a large file or filesystem issue.

## Facts
- Process 44145 has been running for 3:12:01 (3 hours 12 minutes) in S state
- Child process 11994 (PPID 44145) is running git add -A, elapsed 2:20:53, state U (uninterruptible sleep)
- git add -A child has been running over 2 hours, indicating a stuck/hung operation

## Concepts
- git add hung
- process diagnostics
- uninterruptible sleep

_Importance: 6 · Confidence: 1_
