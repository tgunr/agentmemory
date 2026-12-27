---
type: CommandRun
title: ZFS snapshot inspection for user davec
description: Checked hourly snapshots from 04:00 and 02:00 on 2026-12-22
resource: agentmemory://observation/obs_mxykokpq_dd8d0b5fcdfa
tags: ["ZFS snapshots", ".zfs/snapshot", "filesystem backup verification", "commandrun"]
timestamp: 2026-12-22T10:40:16.094679+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

A terminal command inspected ZFS snapshots to verify the existence of user davec's home directory and projects folder across two hourly snapshots. The projects directory is missing from the 04:00 snapshot, while the home directory exists in both snapshots with standard subdirectories.

## Facts
- Command listed /.zfs/snapshot/autosnap_2026-12-22_04:00:11_hourly/Users, /Users/davec, and /Users/davec/projects
- /Users/davec/projects does not exist in the 04:00 snapshot
- /Users/davec exists in the 04:00 snapshot containing .cloudflared, .config, data, and .local directories
- /Users/davec also exists in the earlier 02:00 snapshot
- Exit code 0, no error

## Concepts
- ZFS snapshots
- .zfs/snapshot
- filesystem backup verification

## Files
- `/.zfs/snapshot/autosnap_2026-12-22_04:00:11_hourly/Users/davec`
- `/.zfs/snapshot/autosnap_2026-12-22_02:00:16_hourly/Users/davec`

_Importance: 5 · Confidence: 1_
