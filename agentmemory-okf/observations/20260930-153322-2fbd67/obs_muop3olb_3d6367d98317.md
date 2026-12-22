---
type: CommandRun
title: Git status timeout on imgtagplus repo vs instant on fresh repo
description: Performance comparison: git status --porcelain with core.excludesfile=/dev/null
resource: agentmemory://observation/obs_muop3olb_3d6367d98317
tags: ["git status performance", "core.excludesfile", "repository working tree", "timeout rc=124", "commandrun"]
timestamp: 2026-09-30T22:47:10.653970+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

Ran git status performance tests comparing the imgtagplus repository (which timed out after 45 seconds with core.excludesfile=/dev/null) against a fresh tiny repository (which completed in 0.011 seconds). The dramatic difference suggests the imgtagplus repo has an underlying issue causing git status to hang, possibly related to excludes file handling, working tree size, or filesystem problems. The command was auto-approved despite a delete-in-root-path flag.

## Facts
- Command ran with timeout 45s on /Users/davec/Desktop/DXF/imgtagplus using git -c core.excludesfile=/dev/null status --porcelain
- First test timed out: rc=124, real 0m45.011s, user 0m0.111s, sys 0m0.323s
- Second test on fresh tiny repo /tmp/hermes-verify-gitprobe completed instantly: rc=0, real 0m0.011s
- Command was flagged (delete in root path) and auto-approved by smart approval
- Working directory after command: /private/tmp/hermes-verify-gitprobe
- Exit code of overall command: 0, no error

## Concepts
- git status performance
- core.excludesfile
- repository working tree
- timeout rc=124

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`
- `/tmp/hermes-verify-gitprobe`

_Importance: 5 · Confidence: 1_
