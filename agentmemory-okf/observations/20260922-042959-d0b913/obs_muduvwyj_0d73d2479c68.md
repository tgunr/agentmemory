---
type: CommandRun
title: Git history search reveals OpenWarp renamed to Zap
description: Ran git log -S dev.openwarp in /Users/davec/Work/openwarp
resource: agentmemory://observation/obs_muduvwyj_0d73d2479c68
tags: ["git history search", "project renaming", "OpenWarp 改名", "commandrun"]
timestamp: 2026-09-23T08:43:38.006184+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

Searched git history in /Users/davec/Work/openwarp for commits touching dev.openwarp in app/Cargo.toml. Found 4 commits documenting the project's evolution from zerx-lab/warp through OpenWarp to its current name Zap, including rebranding and localization changes.

## Facts
- Command searched git history for commits changing "dev.openwarp" in app/Cargo.toml
- 4 commits found containing dev.openwarp reference in app/Cargo.toml
- Most recent commit a00ae6cfd renamed project from Warp/OpenWarp to Zap
- Earlier commit 18e43d392 included kairos rebrand and BYOP->localhost changes
- Commit 1f68f3f55 diverged from zerx-lab/warp (OpenWarp) at 8f4eef1
- Commit f41f4bfac included OpenWarp 改名 (renaming) and CJK input classification
- Results written to /tmp/hermes-ow.txt

## Concepts
- git history search
- project renaming
- OpenWarp 改名

## Files
- `app/Cargo.toml`
- `/tmp/hermes-ow.txt`

_Importance: 3 · Confidence: 1_
