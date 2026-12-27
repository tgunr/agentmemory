---
type: CommandRun
title: Terminal inspected ZFS snapshot and directory structure
description: Compared /Users/davec in hourly snapshot with current /home/davec and listed root filesystem
resource: agentmemory://observation/obs_mxykhil9_56eb4a32d31b
tags: ["ZFS snapshots", "filesystem symlinks", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T10:34:46.749075+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

A terminal command explored a ZFS hourly snapshot to compare the contents of /Users/davec at snapshot time against the current /home/davec, then listed the root filesystem. The output confirmed that data is a symlink to /alpha/data and revealed the system uses ZFS datasets mounted under root including alpha, beta, data, dpool, opool, rpool, and tank.

## Facts
- Command ran: ls of /.zfs/snapshot/autosnap_2026-12-22_04:00:11_hourly/Users/davec, filtered listing of /home/davec, and head of ls -la /
- Snapshot directory contained .cloudflared, .config, data, and .local entries
- /home/davec contains .config directory, .local directory, data symlink to /alpha/data, and agents.config.json symlink to .startup/agents.config.json
- Root directory shows Users -> /home symlink, ZFS pools (dpool, opool, rpool, tank), and directories alpha, beta, data owned by davec
- Command completed successfully with exit code 0 and duration of 212ms

## Concepts
- ZFS snapshots
- filesystem symlinks
- terminal command execution

## Files
- `/.zfs/snapshot/autosnap_2026-12-22_04:00:11_hourly/Users/davec`
- `/home/davec`
- `/`

_Importance: 3 · Confidence: 1_
