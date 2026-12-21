---
type: file_edit
title: Remove [beta/data] section from syncoid config
description: Deleted recursive sync dataset entry from /tmp/syncoid.conf-local
resource: agentmemory://observation/obs_mvdpqq25_96e45dbef94d
tags: ["syncoid configuration", "ZFS replication", "INI-style config sections", "recursive dataset sync", "config patch removal", "file_edit"]
timestamp: 2026-10-18T10:59:20.042539+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

The syncoid (ZFS replication) configuration file had its beta/data dataset section deleted, stopping replication of tank/beta/data via the daily template. The remaining beta/design entry and surrounding section structure are unchanged. This appears to be a targeted removal of one dataset from the local replication config.

## Facts
- Removed the entire [beta/data] section: destination_1 = tank/beta/data, use_template = daily, option_recursive = true
- The section was deleted along with its trailing blank line, immediately before [beta/design]
- [beta/design] section remains intact with destination_1 = tank/beta/design and use_template = daily
- Patch applied successfully at diff line ~136; resolved path /private/tmp/syncoid.conf-local
- Lint skipped because no linter exists for .conf-local files
- Config format uses INI-style sections with destination_1, use_template, and option_recursive keys

## Concepts
- syncoid configuration
- ZFS replication
- INI-style config sections
- recursive dataset sync
- config patch removal

## Files
- `/tmp/syncoid.conf-local`
- `/private/tmp/syncoid.conf-local`

_Importance: 4 · Confidence: 1_
