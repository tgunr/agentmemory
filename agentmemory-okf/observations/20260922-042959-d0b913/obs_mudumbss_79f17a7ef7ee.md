---
type: CommandRun
title: Git branch analysis for openwarp rebrand commit
description: Repository at /Users/davec/Work/openwarp
resource: agentmemory://observation/obs_mudumbss_79f17a7ef7ee
tags: ["git branch --contains", "commit SHA comparison", "branch divergence", "commandrun"]
timestamp: 2026-09-23T08:36:10.679536+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A terminal command was run in /Users/davec/Work/openwarp to find which branch contains commit d936ec594 and to compare the main, master, and up/main refs. The commit is on up/main, and all three refs resolve to different SHAs, showing they are divergent branches rather than the same commit.

## Facts
- Commit d936ec594 ("openwarp rebrand") is contained in branch up/main
- main resolves to d8159f6a5677ad6ca4958109085ea2f6a8b225a9
- master resolves to 58464a291f5e5a3a478a24085d55d3a822db364f
- up/main resolves to 5d874456a51cb7c412cfac7c21250f08ba5017f9
- main, master, and up/main all point to different commits

## Concepts
- git branch --contains
- commit SHA comparison
- branch divergence

## Files
- `/Users/davec/Work/openwarp`

_Importance: 4 · Confidence: 1_
