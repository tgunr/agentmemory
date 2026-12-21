---
type: CommandRun
title: Check syncoid ZFS snapshot replication status between local and remote
description: Ran from /Users/davec/.hermes/profiles/systems/workspace/pveroot via ssh to pve.root
resource: agentmemory://observation/obs_mvds442l_67d99f02ad4d
tags: ["ZFS snapshots", "syncoid replication", "zfs list -t snapshot", "commandrun"]
timestamp: 2026-10-18T12:05:43.961180+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

The agent checked whether syncoid replication snapshots exist on both the local pool (alpha/sources) and the remote pool (data1/sources on syncoid.polymicro.net). While the local source has recent syncoid_pve snapshots from today, the remote side has zero syncoid-named snapshots, only autosnap ones. This indicates syncoid replication either has not successfully synced syncoid snapshots to the remote, or the remote does not retain/receive syncoid-sourced snapshots.

## Facts
- Local alpha/sources has syncoid snapshots: syncoid_truenas_2023-04-12 and two syncoid_pve snapshots from today 2026-10-18 at 09:46:00 and 10:32:56 GMT
- Remote data1/sources (syncoid.polymicro.net) has NO syncoid snapshots at all
- Remote data1/sources only contains autosnap snapshots (yearly/daily) from 2025-07-11 through 2026-05-31
- Command exit code was 0; all ssh connections succeeded with BatchMode

## Concepts
- ZFS snapshots
- syncoid replication
- zfs list -t snapshot

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot`

_Importance: 5 · Confidence: 1_
