---
type: CommandRun
title: Inspecting long-running git and repack processes on macOS
description: Shell command queried process tree for PIDs 44145 and 55832
resource: agentmemory://observation/obs_mt78am12_ff76e7b7ee45
tags: ["process inspection", "ps command", "git", "macOS", "uninterruptible sleep", "commandrun"]
timestamp: 2026-08-24T12:44:53.124125+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260824_030002
importance: 5
confidence: 1
---
# Summary

A diagnostic shell command was executed to check the state of long-running processes. PID 50000 is a git commit process spawned by Xcode under parent PID 44145, running for over an hour. PID 55832 appears stuck in uninterruptible sleep state after one hour, while PID 44145 remains sleeping after 4.5 hours, suggesting a potentially blocked git operation or repack.

## Facts
- Command used ps and pgrep to inspect children of PID 44145 and status of PIDs 55832 and 44145
- PID 50000 (child of 44145) is running: /Applications/Xcode.app/Contents/Developer/usr/bin/git -c user.email=hermes@local -c user.name=Hermes commit -qm okf mirror: 2026-08-24T11:22:06Z, elapsed 01:22:47, state S
- PID 55832 has been running for 01:00:18, state U (uninterruptible sleep)
- PID 44145 has been running for 04:38:13, state S (sleeping)
- Shell startup warned nvm is incompatible with npm_config_prefix set to /Users/davec/.local

## Concepts
- process inspection
- ps command
- git
- macOS
- uninterruptible sleep

## Files
- `/Applications/Xcode.app/Contents/Developer/usr/bin/git`

_Importance: 5 · Confidence: 1_
