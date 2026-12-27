---
type: discovery
title: Stuck Xcode git status process consuming 73.8% CPU for ~15 hours
description: Investigating git lock issues in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muop401m_b1ef3fe8b6e0
tags: ["hung git process", "Xcode source control", "git status performance", "discovery"]
timestamp: 2026-09-30T22:47:25.496098+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 6
confidence: 1
---
# Summary

A git status invocation (likely from Xcode's source control integration) has been hung for nearly 15 hours at high CPU, with no lock files present. This stuck process likely blocks or interferes with normal git operations in the imgtagplus repository. The fswatch watchers and multiple mcp-server-git instances are also present but appear idle.

## Facts
- No .git/*.lock files exist in /Users/davec/Desktop/DXF/imgtagplus
- Git process PID 39700 (/Applications/Xcode.app/Contents/Developer/usr/bin/git) running `git status --untracked-files=all --branch --porcelain=2 -z` has been active ~877 minutes (14.6 hours) at 73.8% CPU
- Started Tuesday 3PM; still running as of observation time
- fswatch processes watching ~/.hermes and ~/.startup directories are also running
- Multiple mcp-server-git processes are active (PIDs 76154, 76580, 22194, 33041)

## Concepts
- hung git process
- Xcode source control
- git status performance

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`

_Importance: 6 · Confidence: 1_
