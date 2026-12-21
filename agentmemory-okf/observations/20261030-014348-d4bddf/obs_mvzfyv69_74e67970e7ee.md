---
type: CommandRun
title: ZFS dpool resilver complete and disk SMART status
description: SSH diagnostic on pve for mirror dpool and /dev/sdn,/dev/sdr
resource: agentmemory://observation/obs_mvzfyv69_74e67970e7ee
tags: ["ZFS pool mirror", "resilver", "zpool features", "SMART self-assessment", "Linux block device by-id", "SSH storage diagnostics", "commandrun"]
timestamp: 2026-11-02T15:56:39.628404+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 4
confidence: 1
---
# Summary

A remote diagnostic over SSH on pve showed dpool ONLINE as a two-disk mirror after a 22.7G resilver with zero errors. The mirror consists of a Hitachi 2.7T disk and a WD 1.8T disk, and the WD disk passed SMART. The pool has a feature-compatibility caveat because some requested features are not enabled until zpool upgrade is run.

## Facts
- Host pve has ZFS pool dpool ONLINE as mirror-0 with no known data errors.
- A resilver completed 22.7G in 00:14:03 with 0 errors on Fri Oct 30 01:54:57 2026.
- Pool status warns that some supported and requested features are not enabled; zpool upgrade can enable all features, but the pool may become inaccessible to software that does not support those features.
- /dev/sdn is a 2.7T Hitachi HDS723030ALA640 disk with serial MK0311YHG4M3RA, containing sdn1 as zfs_member and sdn9 as 8M.
- /dev/sdr is a 1.8T WDC WD20EZRX-00D8PB0 disk with serial WD-WCC4M7SKVJT0, containing sdr1 as zfs_member and sdr9 as 8M.
- /dev/disk/by-id includes model/serial and WWN symlinks for both disks and their partitions.
- SMART for /dev/sdr reports Model Family Western Digital Green, Device Model WDC WD20EZRX-00D8PB0, Serial Number WD-WCC4M7SKVJT0, and overall-health self-assessment test result PASSED.
- The remote command exited with code 0.

## Concepts
- ZFS pool mirror
- resilver
- zpool features
- SMART self-assessment
- Linux block device by-id
- SSH storage diagnostics

## Files
- `/dev/sdn`
- `/dev/sdr`

_Importance: 4 · Confidence: 1_
