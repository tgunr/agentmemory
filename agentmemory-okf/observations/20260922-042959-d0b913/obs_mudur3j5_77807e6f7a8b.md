---
type: CommandRun
title: Git history search for dev.openwarp string
description: Searched openwarp repo for commits containing "dev.openwarp"
resource: agentmemory://observation/obs_mudur3j5_77807e6f7a8b
tags: ["git log -S string search", "desktop entry / desktop file ID / WM class", "Windows AUMID / Application User Model ID", "项目重命名 / project rename", "commandrun"]
timestamp: 2026-09-23T08:39:53.247078+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Ran a git log -S search in the openwarp repository to find all commits touching the string "dev.openwarp". The results reveal project history including a rename from Warp/OpenWarp to Zap, Linux desktop entry alignment to dev.openwarp.OpenWarp, and Windows AUMID/publisher unification. This provides context for app ID conventions used across platforms.

## Facts
- Repository path: /Users/davec/Work/openwarp
- Command: git log --all --oneline -S"dev.openwarp" | head -6
- Found 6 commits matching "dev.openwarp": project rename to Zap, Linux desktop file ID alignment, WM class fix, Windows publisher unification to OpenWarp, VERSIONINFO alignment, AUMID registration
- Most recent matching commit: a00ae6cfd "feat: rename project Warp/OpenWarp → Zap"
- Some commit messages are in Chinese (e.g., "让 desktop file ID 与运行时 app id 对齐到 dev.openwarp.OpenWarp")

## Concepts
- git log -S string search
- desktop entry / desktop file ID / WM class
- Windows AUMID / Application User Model ID
- 项目重命名 / project rename

## Files
- `/Users/davec/Work/openwarp`

_Importance: 5 · Confidence: 1_
