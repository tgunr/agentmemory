---
type: CommandRun
title: ZFS snapshot inspection of /Users/davec
description: terminal command listing snapshot contents and prior snapshots
resource: agentmemory://observation/obs_mxyksygw_59f69f91c4a7
tags: ["ZFS snapshots", "filesystem inspection", "commandrun"]
timestamp: 2026-12-22T10:43:40.544042+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

A terminal command inspected ZFS filesystem snapshots to verify the existence and contents of /Users and /Users/davec in the autosnap_2026-12-22_04:00:11_hourly snapshot, and listed prior snapshots from 2026-12-21 for comparison. The command ran successfully with exit code 0.

## Facts
- Snapshot autosnap_2026-12-22_04:00:11_hourly/Users exists (drwxr-xr-x, 3 links, Aug 3 2025)
- Snapshot autosnap_2026-12-22_04:00:11_hourly/Users/davec exists (drwxr-xr-x, 6 links, Nov 5 02:06)
- /Users/davec contents: .cloudflared, .config, data, .local directories
- Prior snapshots from 2026-12-21 exist (00:00:14, 01:00:08, 02:00:25 hourly)
- Command completed successfully, exit_code 0, no error

## Concepts
- ZFS snapshots
- filesystem inspection

## Files
- `/.zfs/snapshot/autosnap_2026-12-22_04:00:11_hourly/Users`
- `/.zfs/snapshot/autosnap_2026-12-22_04:00:11_hourly/Users/davec`

_Importance: 3 · Confidence: 1_
