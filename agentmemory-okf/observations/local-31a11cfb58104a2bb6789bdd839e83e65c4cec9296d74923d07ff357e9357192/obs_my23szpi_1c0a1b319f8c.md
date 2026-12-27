---
type: CommandRun
title: SSH to pve.local: checked ZFS snapshots and pre-fix directory modes
description: Ran command to compare snapshot state before a fix on /alpha/media/itunes
resource: agentmemory://observation/obs_my23szpi_1c0a1b319f8c
tags: ["ZFS snapshots", "directory permissions setgid sticky bit", "SSH remote command execution", "Plex media server filesystem", "commandrun"]
timestamp: 2026-12-24T21:58:53.382321+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

An SSH command was executed on pve.local to list ZFS snapshots of /alpha/media/itunes and inspect directory permissions in the 20:00 snapshot taken before a fix. The output confirms multiple hourly snapshots exist and shows the pre-fix permission state: Music has setgid and sticky bits set, while 5th Dimension has setgid, all owned by plex:plex. This diagnostic step captured baseline filesystem state for comparison after applying a fix.

## Facts
- Command ran via SSH as root@pve.local, exit code 0, duration 687ms, no error
- ZFS snapshots listed for alpha/media/itunes from 2026-12-23 19:00 through 2026-12-24 21:00 hourly
- Pre-fix snapshot: autosnap_2026-12-24_20:00:21_hourly (taken before fix)
- Media.localized mode: drwxr-xr-x, owner plex:plex
- Music directory mode: drwsrwsr-t (setgid + sticky bit), owner plex:plex, 71 entries
- 5th Dimension directory mode: drwxrwsr-x (setgid), owner plex:plex

## Concepts
- ZFS snapshots
- directory permissions setgid sticky bit
- SSH remote command execution
- Plex media server filesystem

## Files
- `/alpha/media/itunes`
- `/alpha/media/itunes/.zfs/snapshot/autosnap_2026-12-24_20:00:21_hourly/Music/Media.localized`
- `/alpha/media/itunes/.zfs/snapshot/autosnap_2026-12-24_20:00:21_hourly/Music/Media.localized/Music`
- `/alpha/media/itunes/.zfs/snapshot/autosnap_2026-12-24_20:00:21_hourly/Music/Media.localized/Music/5th Dimension`

_Importance: 5 · Confidence: 1_
