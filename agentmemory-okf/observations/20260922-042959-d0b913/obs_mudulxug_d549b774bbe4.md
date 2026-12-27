---
type: CommandRun
title: Git history search for dev.openwarp references
description: Searched openwarp repo for commits touching dev.openwarp string and listed branches
resource: agentmemory://observation/obs_mudulxug_d549b774bbe4
tags: ["git history search", "project rebranding / 重命名", "desktop entry / desktop file ID", "Windows AUMID", "VERSIONINFO", "commandrun"]
timestamp: 2026-09-23T08:35:52.595375+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

Searched the openwarp git history for commits referencing the string "dev.openwarp" to understand rebranding and app-id alignment work. Found commits covering the Warp/OpenWarp → Zap rename, Linux desktop file ID alignment to dev.openwarp.OpenWarp, Windows publisher/AUMID/VERSIONINFO unification, and OSS channel AUMID registration. Also enumerated local and remote branches for context.

## Facts
- Command ran in /Users/davec/Work/openwarp: git log --all --oneline -S"dev.openwarp" plus git branch -a
- Commit a00ae6cfd: "feat: rename project Warp/OpenWarp → Zap"
- Commit d936ec594: "fix(linux/oss): 让 desktop file ID 与运行时 app id 对齐到 dev.openwarp.OpenWarp" (align desktop file ID to dev.openwarp.OpenWarp)
- Commit 18f3cb878: "fix: fix desktop entry startup wm class"
- Commit cd40fedbe: "build(windows): 统一 publisher 为 OpenWarp 并对齐 VERSIONINFO" (unify Windows publisher to OpenWarp)
- Commit ab146f6ce: "fix(windows/toast): 注册 AUMID 到注册表 + 让 OSS channel 使用专属 AUMID" (register AUMID in registry, dedicated AUMID for OSS channel)
- Local branches: main, master (current: local)
- Remote branches tracked: origin/HEAD -> origin/master, origin/master, upstream/HEAD -> upstream/master, plus many upstream feature branches

## Concepts
- git history search
- project rebranding / 重命名
- desktop entry / desktop file ID
- Windows AUMID
- VERSIONINFO

## Files
- `/Users/davec/Work/openwarp`

_Importance: 4 · Confidence: 1_
