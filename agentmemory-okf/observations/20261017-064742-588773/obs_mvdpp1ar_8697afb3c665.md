---
type: CommandRun
title: Inspect syncoid.conf dataset sections via SSH
description: Read lines 105-115 and 140-150 of /etc/syncoid/syncoid.conf on host pve.root
resource: agentmemory://observation/obs_mvdpp1ar_8697afb3c665
tags: ["syncoid configuration", "syncoid.conf", "ZFS replication", "ZFS dataset replication options", "option_recursive", "option_skip_parent", "use_template daily", "SSH remote config inspection", "commandrun"]
timestamp: 2026-10-18T10:58:01.295028+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 3
confidence: 1
---
# Summary

Ran an SSH command to read two ranges of the remote syncoid configuration on pve.root, revealing ZFS replication entries for alpha and beta datasets. Each section maps a source dataset to a destination under tank/ and uses the daily template, with option_recursive and option_skip_parent flags varying per section. This establishes the actual replication layout and option conventions used in the config.

## Facts
- Command: ssh pve.root with sed -n "105,115p" and sed -n "140,150p" on /etc/syncoid/syncoid.conf, separated by a "=====" echo marker; exit code 0
- Lines 105-107 are the tail of a section (header above line 105, likely tank/alpha/vz): destination_1 = tank/alpha/vz, use_template = daily, option_skip_parent = true
- Section [alpha/windows]: destination_1 = tank/alpha/windows, use_template = daily, option_recursive = true, option_skip_parent = true
- Line 115 begins section header [alpha/work] (contents not shown)
- Section [beta/ai]: destination_1 = tank/beta/ai, use_template = daily, option_recursive = true
- Section [beta/data]: destination_1 = tank/beta/data, use_template = daily, option_recursive = true
- Line 150 begins section header [beta/design] (contents not shown)
- All sections follow INI-style [pool/dataset] headers mapping ZFS datasets to tank/<pool>/<dataset> destinations with common use_template = daily

## Concepts
- syncoid configuration
- syncoid.conf
- ZFS replication
- ZFS dataset replication options
- option_recursive
- option_skip_parent
- use_template daily
- SSH remote config inspection

## Files
- `/etc/syncoid/syncoid.conf`

_Importance: 3 · Confidence: 1_
