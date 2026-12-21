---
type: CommandRun
title: Check llama.cpp size on pve.local: 14M, all in .git
description: Diagnostic SSH du/ls of ~/llama.cpp to assess repo footprint
resource: agentmemory://observation/obs_mtg3koa1_a117177ea4ad
tags: ["SSH remote disk inspection", "git repository size", "pack files", "llama.cpp setup", "working tree checkout", "commandrun"]
timestamp: 2026-08-30T17:42:40.102245+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

An SSH-based size audit on pve.local showed that /home/davec/llama.cpp occupies 14M and that the entire footprint lives in its .git directory, with no visible files in the working tree and no .pack files found. This suggests a partial/cloned-but-unchecked-out or shallow/incomplete llama.cpp repository that would need `git checkout`/`git pull` before building anything.

## Facts
- Ran via SSH to host pve.local as user davec (exit code 0, no errors)
- ~/llama.cpp (/home/davec/llama.cpp) total size: 14M
- ~/llama.cpp/.git is also 14M, i.e. essentially 100% of the directory size
- ls ~/llama.cpp | head returned no entries, indicating the working tree has no visible files (only .git)
- find ~/llama.cpp/.git -name "*.pack" -exec ls -la {} \; returned nothing — no packfiles present

## Concepts
- SSH remote disk inspection
- git repository size
- pack files
- llama.cpp setup
- working tree checkout

## Files
- `/home/davec/llama.cpp`
- `/home/davec/llama.cpp/.git`

_Importance: 4 · Confidence: 1_
