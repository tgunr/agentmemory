---
type: CommandRun
title: ZFS snapshot cleanup via nested SSH timed out after 300s
description: ssh pve.root → root@syncoid.polymicro.net, targeting data1/sources
resource: agentmemory://observation/obs_mvdsy22v_67ce2badba0b
tags: ["ZFS snapshot destruction", "nested SSH", "command timeout", "zpool list", "commandrun"]
timestamp: 2026-10-18T12:29:01.048721+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

A bulk ZFS snapshot destruction command was executed over a double-SSH hop to clean up old snapshots on data1/sources while preserving a specific autosnap. The operation did not complete within the 300s foreground timeout and was killed, leaving the cleanup state unknown. The command may need a longer timeout or background execution to finish.

## Facts
- Command exited with code 124 after hitting the 300-second timeout
- Nested SSH chain: local → pve.root → root@syncoid.polymicro.net
- Target ZFS dataset: data1/sources; snapshots to be destroyed recursively
- Snapshot autosnap_2026-05-31_04:03:29 was excluded from destruction
- Post-destroy steps included counting remaining snapshots and running zpool list -o name,alloc,free,cap data1
- Working directory: /Users/davec/.hermes/profiles/systems/workspace/pveroot
- Hint suggests raising timeout (foreground max 600s) or using background=true with notify_on_complete=true

## Concepts
- ZFS snapshot destruction
- nested SSH
- command timeout
- zpool list

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot`

_Importance: 4 · Confidence: 1_
