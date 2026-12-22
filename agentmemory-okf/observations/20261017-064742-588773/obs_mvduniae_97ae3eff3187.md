---
type: CommandRun
title: Failed to kill paused zfs receive processes due to awk escaping errors
description: Nested SSH command to root@syncoid.polymicro.net via pve.root
resource: agentmemory://observation/obs_mvduniae_97ae3eff3187
tags: ["ZFS replication", "zfs receive", "mbuffer", "SSH tunneling", "process management", "Syncoid", "commandrun"]
timestamp: 2026-10-18T13:16:48.081970+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

A remote cleanup command was run to kill paused ZFS receive processes on syncoid.polymicro.net through a nested SSH connection. The awk commands used to extract process IDs failed due to shell escaping problems with nested quotes, so the kill pipelines did not actually terminate any processes. Three zfs receive/mbuffer processes were still running afterward, and the source dataset data1/sources was listed with 490G used and 435G referenced.

## Facts
- Command executed via double SSH hop: pve.root then root@syncoid.polymicro.net
- Awk syntax errors occurred because nested quote escaping broke `{print \$2}` into malformed awk source
- Two kill pipelines targeted "zfs receive" and "sh -c.*mbuffer.*zfs receive" processes but neither extracted PIDs successfully
- 3 zfs receive/mbuffer processes remained running after the kill attempt
- ZFS dataset data1/sources shows 490G used and 435G referenced
- Command exited with code 0 despite the awk errors

## Concepts
- ZFS replication
- zfs receive
- mbuffer
- SSH tunneling
- process management
- Syncoid

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot`

_Importance: 4 · Confidence: 1_
