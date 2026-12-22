---
type: CommandRun
title: Remote ZFS status check via double SSH hop
description: Executed from pveroot workspace with 180s timeout
resource: agentmemory://observation/obs_mvdx0oxy_4063cb8c9821
tags: ["ZFS", "zpool", "SSH double hop", "syncoid", "zfs receive", "commandrun"]
timestamp: 2026-10-18T14:23:02.450950+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

A monitoring command checked ZFS pool and dataset status on a remote host through a double SSH tunnel. The output shows data1/sources using 516G of 435G referenced data, the data1 pool at 74% capacity, and six active replication-related processes. This indicates ongoing or recent syncoid/zfs receive activity on the target system.

## Facts
- Command ran sleep 120 then SSHed to pve.root, which SSHed to syncoid.polymicro.net via BatchMode with id_rsa.pve.root key
- ZFS dataset data1/sources reports 516G used and 435G referenced
- Zpool data1 reports 1.32T allocated, 454G free, 74% capacity
- Remote host has 6 processes matching zfs receive, mbuffer, or syncoid
- Command completed with exit code 0 and no error

## Concepts
- ZFS
- zpool
- SSH double hop
- syncoid
- zfs receive

_Importance: 5 · Confidence: 1_
