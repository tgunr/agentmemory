---
type: file_edit
title: Remove alpha/windows section from syncoid.conf-local
description: Patch deleted a ZFS replication section from the local Syncoid config
resource: agentmemory://observation/obs_mvdpqpwe_6dab55122614
tags: ["Syncoid configuration", "Sanoid", "ZFS replication", "config section removal", "daily snapshot template", "file_edit"]
timestamp: 2026-10-18T10:59:19.835096+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

A patch removed the entire [alpha/windows] replication section from the Syncoid configuration file, dropping the tank/alpha/windows destination along with its daily template, recursive, and skip-parent options. This appears to be a cleanup of ZFS replication targets, possibly decommissioning the alpha/windows dataset from backup/sync.

## Facts
- Edited file: /tmp/syncoid.conf-local (resolved to /private/tmp/syncoid.conf-local)
- Removed config section [alpha/windows] containing: destination_1 = tank/alpha/windows, use_template = daily, option_recursive = true, option_skip_parent = true
- Patch applied successfully; the [alpha/work] section remains intact and follows immediately
- The preceding block ending in use_template = daily and option_skip_parent = true (for another dataset) is unchanged; 6 lines deleted at line ~106
- Lint skipped: no linter available for .conf-local files

## Concepts
- Syncoid configuration
- Sanoid
- ZFS replication
- config section removal
- daily snapshot template

## Files
- `/tmp/syncoid.conf-local`
- `/private/tmp/syncoid.conf-local`

_Importance: 4 · Confidence: 1_
