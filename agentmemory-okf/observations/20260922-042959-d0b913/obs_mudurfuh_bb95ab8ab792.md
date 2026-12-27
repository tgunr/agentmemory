---
type: CommandRun
title: Find git branch containing commit d936ec594
description: Ran in /Users/davec/Work/openwarp
resource: agentmemory://observation/obs_mudurfuh_bb95ab8ab792
tags: ["git branch --contains", "commit ancestry lookup", "commandrun"]
timestamp: 2026-09-23T08:40:09.206602+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

A terminal command searched all local and remote git branches for commit d936ec594 using git branch -a --contains. The result shows that up/main is the only branch containing this commit, confirming the commit is part of that branch's history.

## Facts
- Commit hash searched: d936ec594
- Branch containing the commit: up/main
- Working directory: /Users/davec/Work/openwarp
- Command exit code: 0

## Concepts
- git branch --contains
- commit ancestry lookup

## Files
- `/Users/davec/Work/openwarp`

_Importance: 3 · Confidence: 1_
