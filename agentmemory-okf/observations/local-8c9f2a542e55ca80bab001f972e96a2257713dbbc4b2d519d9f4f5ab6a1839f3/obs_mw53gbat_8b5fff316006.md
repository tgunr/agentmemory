---
type: FileRead
title: ZFS sanoid/syncoid replication reference loaded
description: Reference notes on sanoid/syncoid configuration and ZFS receive targets
resource: agentmemory://observation/obs_mw53gbat_8b5fff316006
tags: ["ZFS replication", "sanoid", "syncoid", "zfs receive / zfs send", "canmount mount policy", "snapshot templates autosnap autoprune", "ZFS encryption keyservice", "fileread"]
timestamp: 2026-11-06T14:52:55.731118+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 2
confidence: 1
---
# Summary

The agent loaded a reference document on sanoid and syncoid for ZFS replication hosts. The key practical takeaway is that receive targets do not need their mountpoints or canmount enabled for replication itself, but do need them for any file-level reads or consumers, and mount policy should be verified after the first replicated run because children inherit parent canmount settings.

## Facts
- sanoid config is at /etc/sanoid/sanoid.conf (alt /usr/local/etc/sanoid/sanoid.conf); syncoid per-host mappings are in /etc/syncoid/syncoid.conf with destination_N / source_N entries used by timers.
- use_template = backup implies autosnap=no and autoprune=yes: the destination receives and prunes snapshots but never creates its own.
- use_template = production implies autosnap=yes; it is a source pool and must stay mounted for anything reading via the filesystem, though not for zfs send itself.
- autosnap=no on a pool is the clearest local signal that it is a receive target rather than live data.
- zfs receive writes to a dataset regardless of mountpoint or canmount, since syncoid drives zfs send | zfs recv; a destination-only dataset can safely carry canmount=off.
- --delete-target-snapshots and --force-delete act on snapshots, not paths, and sanoid autoprune also works on unmounted datasets.
- A mountpoint is needed for file-level restore/verification (rsync compare, ls of the received tree), file-based consumers such as SMB/NFS shares and media servers, and backup pullers that read by path instead of zfs send; encrypted targets need a keyservice/keyfile loaded per mount, so check zfs get keystatus before assuming canmount=off is inert.
- Verification steps: run syncoid --no-sync-snap --no-privilege-elevation <src> <dst> on one small dataset and check exit 0; then zfs list -H -o name,written -r <dst-pool> | sort -k2 -h | tail -3 to confirm written is advancing across nightly runs; then zfs get canmount -r <dst-pool> expecting off everywhere, since a zfs receive-re-parented child inherits local canmount from its parent and a dataset may silently become on after the first replicated run.

## Concepts
- ZFS replication
- sanoid
- syncoid
- zfs receive / zfs send
- canmount mount policy
- snapshot templates autosnap autoprune
- ZFS encryption keyservice

## Files
- `references/sanoid-syncoid.md`

_Importance: 2 · Confidence: 1_
