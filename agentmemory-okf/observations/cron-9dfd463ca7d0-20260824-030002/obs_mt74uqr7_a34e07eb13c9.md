---
type: CommandRun
title: git add -A still running as child of PID 44145
description: Process inspection of PID 44145 and its children
resource: agentmemory://observation/obs_mt74uqr7_a34e07eb13c9
tags: ["git add hang", "uninterruptible sleep", "process inspection", "commandrun"]
timestamp: 2026-08-24T11:08:33.904555+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260824_030002
importance: 5
confidence: 1
---
# Summary

A process inspection revealed that PID 44145 has a long-running child `git add -A` (PID 11994) that has been running for over two hours in uninterruptible sleep state. This indicates the git add operation is stuck, likely on disk I/O, and may need to be killed or investigated.

## Facts
- Child process PID 11994 (PPID 44145) is running /Applications/Xcode.app/Contents/Developer/usr/bin/git add -A
- git add -A has elapsed 02:10:45 with 1:57.76 CPU time and state U (uninterruptible sleep)
- Parent process PID 44145 has been alive 03:01:53 in state S
- State U indicates the git add is likely blocked on disk I/O

## Concepts
- git add hang
- uninterruptible sleep
- process inspection

_Importance: 5 · Confidence: 1_
