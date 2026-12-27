---
type: CommandRun
title: Git repair restored deleted files in agentmemory repo via SSH
description: Ran remote git status and restore on davec@pve.local:/beta/ai/agentmemory
resource: agentmemory://observation/obs_mu704zq5_4a3eaedcf242
tags: ["git restore", "deleted file recovery", "git remote configuration", "branch tracking", "commandrun"]
timestamp: 2026-09-18T13:36:16.346437+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

An SSH command inspected git remotes, branch configuration, and superproject status on the remote agentmemory repository, then executed git restore to recover deleted files from local ZFS storage. The repair succeeded with zero deletions remaining, leaving 35284 tracked files and 28946 files present in the worktree.

## Facts
- Connected via SSH to davec@pve.local with BatchMode and 10s connect timeout
- Repository path: /beta/ai/agentmemory/agentmemory-okf
- Two remotes configured: gh (https://github.com/rohitg00/agentmemory.git) and origin (git@github.com:tgunr/agentmemory.git)
- HEAD is on branch kilo; branch.kilo.remote is origin, branch.kilo.merge is refs/heads/kilo
- Not a superproject (git rev-parse --show-superproject-working-tree returned empty)
- git restore -- agentmemory-okf completed in 8.378s total; restored deleted files from local ZFS
- After repair: 2003 git status porcelain lines, 0 deletions remaining, 35284 tracked files, 28946 worktree files
- Command exit code: 0

## Concepts
- git restore
- deleted file recovery
- git remote configuration
- branch tracking

## Files
- `/beta/ai/agentmemory/agentmemory-okf`

_Importance: 5 · Confidence: 1_
