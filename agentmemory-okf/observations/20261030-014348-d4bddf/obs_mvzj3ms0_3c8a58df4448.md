---
type: CommandRun
title: Syncoid status on pve: snapshot destroy warning and movies sync
description: Remote log check on pve.root after a 290-second sleep
resource: agentmemory://observation/obs_mvzj3ms0_3c8a58df4448
tags: ["syncoid", "ZFS snapshots", "incremental replication", "zfs destroy failure", "snapshot cleanup", "commandrun"]
timestamp: 2026-11-02T17:24:20.875830+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 4
confidence: 1
---
# Summary

A post-tool check waited 290 seconds and then inspected syncoid logs on pve. The log markers show the beta/ai and alpha/media runners had reached later stages around 11:10 CST, but media.log recorded a failed zfs destroy cleanup for an old itunes snapshot. It also showed a large incremental movies replication being sent, so this is a cleanup warning plus active replication rather than a fully completed sync.

## Facts
- Remote host was pve (hostname -s) and the command ran as root over ssh pve.root at Mon Nov 2 11:24:20 AM CST 2026.
- /root/syncoid-fix-20261102.log showed runner beta/ai completed at 11:09:46 AM CST and runner alpha/media completed at 11:10:08 AM CST via === markers.
- /var/log/syncoid/alpha/media.log warned that zfs destroy of tank/alpha/media/itunes@syncoid_pve_2026-11-01_23:02:04-GMT-06:00 failed with code 256.
- The last media.log line showed an incremental send from alpha/media/movies@syncoid_truenas_2023-04-12:19:13:40-GMT-05:00 to syncoid_pve_2026-11-02_11:11:54-GMT-06:00 for tank/alpha/media/movies, approximately 143.9 GB.
- The terminal command exited 0 despite the WARNING; the media.log tail was truncated to the first 200 characters per the command.

## Concepts
- syncoid
- ZFS snapshots
- incremental replication
- zfs destroy failure
- snapshot cleanup

## Files
- `/root/syncoid-fix-20261102.log`
- `/var/log/syncoid/alpha/media.log`

_Importance: 4 · Confidence: 1_
