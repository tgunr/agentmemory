---
type: CommandRun
title: Git state comparison via SSH on pve.local
description: Compared origin/linux, local linux, and bitbucket/linux branch SHAs on remote server
resource: agentmemory://observation/obs_mwb2mukt_e22418355ac1
tags: ["git", "SSH", "remote repository comparison", "fast-forward merge", "diverged branches", "commandrun"]
timestamp: 2026-11-10T19:16:38.090620+00:00
source: agentmemory
session_id: local-e1125060688edc01601a1c41bbcd4927aa4a0634cda8b94c012c878353651b60
importance: 5
confidence: 1
---
# Summary

A diagnostic SSH command compared git branch states on pve.local across three remotes/branches. It confirmed local linux (e7282bf7) has diverged from origin/linux (e345fb9e) with 56 unique commits, so a fast-forward merge from origin/linux into local linux is not possible. Server-side bare repo refs were also enumerated.

## Facts
- SSH target: davec@pve.local, repo path /home/davec/usr
- origin/linux sha: e345fb9eb8c6e8b6cfd8936eaf6038b653316bcb
- local linux sha: e7282bf789849833fa634a87db3c700ca9763068
- bitbucket/linux sha: 65871d2ab0b349c4b0dc1ac5d6d03c544dc7a43a
- Server repo /repository/user/usr.git refs/heads: linux, local, master
- local linux is NOT an ancestor of origin/linux; branches have diverged
- local linux has 56 unique commits vs origin/linux
- Exit code: 0, no error

## Concepts
- git
- SSH
- remote repository comparison
- fast-forward merge
- diverged branches

## Files
- `/home/davec/usr`
- `/repository/user/usr.git`

_Importance: 5 · Confidence: 1_
