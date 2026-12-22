---
type: CommandRun
title: Sanoid/Syncoid monitoring warnings email read via himalaya
description: Read email message 369826 showing ZFS replication destination failures
resource: agentmemory://observation/obs_mxwv99v6_c84b998b17a9
tags: ["ZFS replication", "Sanoid Syncoid", "email monitoring", "himalaya CLI", "backup warnings", "commandrun"]
timestamp: 2026-12-21T06:00:45.618881+00:00
source: agentmemory
session_id: local-6aa552cff264ae3f931156a6b85a089eb813771518d97fa71aae6dd0cfbbb923
importance: 5
confidence: 1
---
# Summary

A terminal command read email message 369826 via the himalaya CLI, revealing Sanoid/Syncoid monitoring warnings about inaccessible ZFS replication destinations on root@syncoid.polymicro.net and missing snapshots on tank/alpha/media, tank/alpha/sites, and tank/dpool. The command completed successfully with exit code 0 in 1150ms, surfacing backup/sync health issues that require attention.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 369826
- Email from root@localhost to root@localhost, Subject: Sanoid/Syncoid Monitoring: Warnings
- Date: Mon, 21 Dec 2026 00:00:30 -0600
- 6 warnings found on pve host: data1/data, data1/repository, data1/sources inaccessible on root@syncoid.polymicro.net
- No snapshots found on destination tank/alpha/media, tank/alpha/sites, tank/dpool
- Exit code 0, duration 1150ms, task_id: cron:4146a8cc1cca:ce6aaaca6ae44ab78093aaac5390c409

## Concepts
- ZFS replication
- Sanoid Syncoid
- email monitoring
- himalaya CLI
- backup warnings

_Importance: 5 · Confidence: 1_
