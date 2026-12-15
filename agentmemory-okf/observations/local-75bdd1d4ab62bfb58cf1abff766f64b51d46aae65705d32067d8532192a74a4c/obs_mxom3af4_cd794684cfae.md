---
type: decision
title: GitKraken Hang Repair Strategy Selection
description: User selected full repair for GitKraken/OpenWarp hang
resource: agentmemory://observation/obs_mxom3af4_cd794684cfae
tags: ["GitKraken hang", "process management", "Git index lock", "iCloud file materialization", "OpenWarp", "decision"]
timestamp: 2026-12-15T11:22:00.448660+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 6
confidence: 1
---
# Summary

The user chose the most comprehensive repair option to address a GitKraken hang involving OpenWarp files stored in iCloud. This involves cleaning up stale locks, orphan processes, and re-materializing the file tree to ensure a stable environment.

## Facts
- GitKraken hang caused by hung tree and orphan git/LFS processes (PIDs 40922/6668)
- Selected strategy: Full repair
- Repair steps: Kill hung tree, materialize OpenWarp files from iCloud, remove stale index.lock, refresh git index, relaunch/verify

## Concepts
- GitKraken hang
- process management
- Git index lock
- iCloud file materialization
- OpenWarp

_Importance: 6 · Confidence: 1_
