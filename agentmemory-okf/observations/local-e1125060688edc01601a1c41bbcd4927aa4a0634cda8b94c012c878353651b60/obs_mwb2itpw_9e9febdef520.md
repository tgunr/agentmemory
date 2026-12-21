---
type: CommandRun
title: Git branch and commit comparison via SSH on pve.local
description: Ran git comparison commands in /home/davec/usr on remote host pve.local
resource: agentmemory://observation/obs_mwb2itpw_9e9febdef520
tags: ["git branch comparison", "git rev-list commit counting", "ssh remote command execution", "git status working tree", "commandrun"]
timestamp: 2026-11-10T19:13:30.353144+00:00
source: agentmemory
session_id: local-e1125060688edc01601a1c41bbcd4927aa4a0634cda8b94c012c878353651b60
importance: 4
confidence: 1
---
# Summary

Executed an SSH command on pve.local to compare git branch ancestry and commit counts between pve master, bb master, and bb/linux branches. The command also listed local working tree changes, showing two modified files and five untracked files in /home/davec/usr.

## Facts
- SSH target: davec@pve.local, working directory: /home/davec/usr
- Branches containing bb linux tip commit 65871d2: remotes/origin/linux
- pve master is ahead of bb master by 56 commits
- bb master not in pve master: 0 commits
- bb linux not in pve linux: 9 commits
- Local modified files: bin/bootinfoscript, bin/rsyncf
- Local untracked files: bin/IPv6_tools/IPv6tool, bin/bincmp/bincmp, bin/checker
- Exit code: 0, no errors

## Concepts
- git branch comparison
- git rev-list commit counting
- ssh remote command execution
- git status working tree

## Files
- `/home/davec/usr`

_Importance: 4 · Confidence: 1_
