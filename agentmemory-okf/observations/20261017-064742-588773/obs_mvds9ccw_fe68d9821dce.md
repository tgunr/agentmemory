---
type: CommandRun
title: Checked remote ZFS dataset and syncoid connectivity
description: SSH via pve.root to syncoid.polymicro.net inspected data1/sources
resource: agentmemory://observation/obs_mvds9ccw_fe68d9821dce
tags: ["ZFS dataset", "syncoid snapshots", "ZFS send/recv", "SSH connectivity", "commandrun"]
timestamp: 2026-10-18T12:09:47.980980+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

Ran a chained SSH command from pve.root to syncoid.polymicro.net to verify the state of ZFS dataset data1/sources, confirm no syncoid snapshots exist, and test send/recv connectivity. All checks passed, confirming the remote dataset is reachable and ready for replication work.

## Facts
- ZFS dataset data1/sources on remote: 578G used, 330G available, 435G referenced
- No syncoid snapshots exist on remote data1/sources
- ZFS send/recv connectivity test succeeded via SSH key /root/.ssh/id_rsa.pve.root
- Command exit code was 0 with no errors
- Workdir: /Users/davec/.hermes/profiles/systems/workspace/pveroot

## Concepts
- ZFS dataset
- syncoid snapshots
- ZFS send/recv
- SSH connectivity

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot`

_Importance: 4 · Confidence: 1_
