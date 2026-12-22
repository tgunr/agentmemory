---
type: file_edit
title: Added wedged-diagnostic reference to SKILL.md
description: Patch inserted a new reference bullet into the MLX serving skill documentation
resource: agentmemory://observation/obs_mta9c5ia_d0c9f614db23
tags: ["MLX serving diagnostics", "wedged process recovery", "launchd / launchctl", "kickstart -k", "documentation update", "file_edit"]
timestamp: 2026-08-26T15:37:23.166794+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 4
confidence: 1
---
# Summary

A patch edit added a new documentation reference entry to SKILL.md covering wedged MLX serve process diagnosis and recovery. The entry explains how to identify a process that appears alive (HTTP 200 on /v1/models) but is actually wedged on chat/completions, and how to recover using pkill and launchctl load, including the kickstart -k mid-generation trigger.

## Facts
- Modified file: /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md
- Added entry for references/wedged-diagnostic.md describing how to distinguish a wedged-but-alive serve (process up, /v1/models returns 200, chat/completions hangs) from a truly-down one
- Documents recovery via pkill + launchctl load, including the kickstart -k mid-generation wedge trigger
- Patch succeeded; lint skipped for .md files

## Concepts
- MLX serving diagnostics
- wedged process recovery
- launchd / launchctl
- kickstart -k
- documentation update

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 4 · Confidence: 1_
