---
type: CommandRun
title: Verified openwarp and OpenWarp Git repositories match
description: Terminal check of inodes, .git metadata, branches, stashes, and tags
resource: agentmemory://observation/obs_mumzjqvr_a6fcca1aefa9
tags: ["Git repository comparison", "inode hardlink detection", "Git branch/stash/tag state", "Cargo.lock dependency pinning", "提交 Cargo.lock 锁定依赖版本", "commandrun"]
timestamp: 2026-09-29T18:04:03.921896+00:00
source: agentmemory
session_id: 20260929_130141_613c62
importance: 5
confidence: 1
---
# Summary

A terminal diagnostic compared two nearby working trees, openwarp and OpenWarp, to determine whether they were clones or hardlinks. Matching Cargo.toml inode, .git metadata, branch tips, branch lists, stashes, and tag counts indicate the two repository states are effectively identical, consistent with hardlinked/cloned copies.

## Facts
- Command exited 0 while comparing ~/Desktop/openwarp and ~/Desktop/OpenWarp.
- openwarp/Cargo.toml and OpenWarp/Cargo.toml share inode 847926976.
- Both .git directories are 414M.
- .git HEAD, config, and packed-refs are identical between the two repositories.
- local branch tip is 424480b050945870c7773c1a64cced9f13a62adb in both repositories.
- Branch listings are identical: local 424480b05 [origin/local] Merge remote-tracking branch 'upstream/master' into local; main d8159f6a5 [origin/master: ahead 169, behind 2148] Merge branch 'develop'; master 58464a291 [origin/master] multi-team PR 0 Context foundation: TeamContext and TeamRenderContext (#15348); up/main 5d874456a fix(build): 提交 Cargo.lock 锁定依赖版本.
- Stash lists are identical: three stashes on up/main with WIP on up/main and one on master with WIP on master, numbered stash@{0} through stash@{3} in each repository.
- Tag counts are 105 in each repository.

## Concepts
- Git repository comparison
- inode hardlink detection
- Git branch/stash/tag state
- Cargo.lock dependency pinning
- 提交 Cargo.lock 锁定依赖版本

## Files
- `openwarp/Cargo.toml`
- `OpenWarp/Cargo.toml`
- `openwarp/.git/HEAD`
- `openwarp/.git/config`
- `openwarp/.git/packed-refs`
- `OpenWarp/.git/HEAD`
- `OpenWarp/.git/config`
- `OpenWarp/.git/packed-refs`

_Importance: 5 · Confidence: 1_
