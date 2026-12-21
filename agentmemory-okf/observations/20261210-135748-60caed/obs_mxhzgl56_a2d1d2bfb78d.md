---
type: CommandRun
title: Set core.sharedRepository=false in LaserUV repo
description: Inspected local and global Git sharedRepository settings, then disabled it locally
resource: agentmemory://observation/obs_mxhzgl56_a2d1d2bfb78d
tags: ["git config", "core.sharedRepository", "core.fsmonitor", "repository-local configuration", "commandrun"]
timestamp: 2026-12-10T20:01:52.650351+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 3
confidence: 1
---
# Summary

The terminal checked sharedRepository configuration at both repository and global levels, finding local value 2 and global value all. It then overrode the setting locally in LaserUV to false, ensuring that repository does not inherit the global sharedRepository=all behavior. The resulting local config also confirmed core.fsmonitor=false.

## Facts
- /Volumes/projects/Products had local core.sharedRepository=2 (rc=0)
- Global core.sharedRepository was set to all (rc=0)
- In /Volumes/projects/Products/LaserUV, core.sharedRepository was set to false locally
- Local config: core.sharedrepository=false and core.fsmonitor=false
- Command exit code was 0 with no error

## Concepts
- git config
- core.sharedRepository
- core.fsmonitor
- repository-local configuration

## Files
- `/Volumes/projects/Products/.git/config`
- `/Volumes/projects/Products/LaserUV/.git/config`

_Importance: 3 · Confidence: 1_
