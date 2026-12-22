---
type: CommandRun
title: Checked status of long-running git process
description: Process 11994 running git add -A under Xcode
resource: agentmemory://observation/obs_mt71y7jm_aaa42dec6552
tags: ["process monitoring", "ps command", "uninterruptible sleep state", "git add", "commandrun"]
timestamp: 2026-08-24T09:47:16.783685+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260824_030002
importance: 4
confidence: 1
---
# Summary

A process status check was run on PID 11994, revealing a git add -A command launched from Xcode that has been running for nearly 50 minutes in uninterruptible sleep state. The output also surfaced an nvm/npm_config_prefix environment conflict and DISPLAY configuration.

## Facts
- Command: ps -o pid,etime,time,state,rss,command -p 11994 2>/dev/null | tail -1
- Process 11994: /Applications/Xcode.app/Contents/Developer/usr/bin/git add -A
- Elapsed time: 49:28, CPU time: 1:15.51, State: U (uninterruptible sleep), RSS: 14640 KB
- Shell wrapper PID: 25733, bash shell, 15 second timeout
- Environment warning: nvm incompatible with npm_config_prefix=/Users/davec/.local

## Concepts
- process monitoring
- ps command
- uninterruptible sleep state
- git add

## Files
- `/Applications/Xcode.app/Contents/Developer/usr/bin/git`

_Importance: 4 · Confidence: 1_
