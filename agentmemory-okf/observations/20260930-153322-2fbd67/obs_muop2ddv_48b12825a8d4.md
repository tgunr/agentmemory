---
type: CommandRun
title: git status timed out on large repository
description: Ran in /Users/davec/Desktop/DXF/imgtagplus with 180s cap
resource: agentmemory://observation/obs_muop2ddv_48b12825a8d4
tags: ["git status performance", "large git repository", "timeout command", "commandrun"]
timestamp: 2026-09-30T22:46:09.473199+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

A diagnostic command checked repository size and timed `git status --porcelain`. The repo contains 10649 tracked files, but `git status` could not complete within the 180-second cap and was killed by `timeout`, leaving an empty output file. This indicates the working tree status operation is prohibitively slow at this scale.

## Facts
- Repository has 10649 tracked files
- `git status --porcelain` exceeded 180s timeout (rc=124)
- Output file /tmp/hermes-verify-st2.txt is empty (0 lines)
- real 3m0.015s, user 0m0.118s, sys 0m0.391s

## Concepts
- git status performance
- large git repository
- timeout command

## Files
- `/tmp/hermes-verify-st2.txt`
- `/Users/davec/Desktop/DXF/imgtagplus`

_Importance: 5 · Confidence: 1_
