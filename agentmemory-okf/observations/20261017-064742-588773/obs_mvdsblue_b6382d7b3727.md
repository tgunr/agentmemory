---
type: CommandRun
title: SSH ZFS snapshot inspection failed due to DNS resolution
description: Attempted remote ZFS snapshot and pool inventory via SSH
resource: agentmemory://observation/obs_mvdsblue_b6382d7b3727
tags: ["SSH", "ZFS snapshots", "ZFS pool space", "DNS resolution failure", "zfs list", "zpool list", "commandrun"]
timestamp: 2026-10-18T12:11:33.587229+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 2
confidence: 1
---
# Summary

An SSH command was run to inspect ZFS snapshots on data1/sources and pool space on data1, but the remote hostname could not be resolved. As a result, no snapshot or pool data was retrieved, and DNS or hostname availability needs to be checked.

## Facts
- SSH command targeted root@syncoid.polymicro.net with BatchMode=yes and ConnectTimeout=8.
- Connection failed before execution with: ssh: Could not resolve hostname syncoid.polymicro.net: nodename nor servname provided, or not known.
- Exit code was 255.
- The intended remote commands were zfs list -t snapshot -o name,creation,used,refer -s creation -r data1/sources and zpool list -o name,size,alloc,free,cap,health data1.
- No snapshot or pool space data was returned.
- Working directory was /Users/davec/.hermes/profiles/systems/workspace/pveroot.

## Concepts
- SSH
- ZFS snapshots
- ZFS pool space
- DNS resolution failure
- zfs list
- zpool list

_Importance: 2 · Confidence: 1_
