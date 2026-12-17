---
type: CommandRun
title: Read cron job error messages
description: Inspecting system mail for syncoid-runner failures
resource: agentmemory://observation/obs_mxq8cfow_079e99e94f1a
tags: ["ZFS dataset error", "cron job failure", "syncoid-runner", "system mail inspection", "commandrun"]
timestamp: 2026-12-16T14:32:44.912423+00:00
source: agentmemory
session_id: local-32d6d042d29fda61c61443d6e6d0ad15f77c8614a8e4ff3f82c20fbd0299cbf9
importance: 5
confidence: 1
---
# Summary

The user checked system mail logs to diagnose cron failures. The logs reveal that the syncoid-runner script is failing because it cannot find the 'alpha/mysql' ZFS dataset.

## Facts
- Two cron job failures detected via 'himalaya' mail reader
- Error: "Error listing snapshots for alpha/mysql: cannot open 'alpha/mysql': dataset does not exist"
- Affected script: /usr/local/bin/syncoid-runner
- Affected datasets: rpool/ROOT/pve-1 (cleanup context), beta/design, and alpha/mysql

## Concepts
- ZFS dataset error
- cron job failure
- syncoid-runner
- system mail inspection

## Files
- `/usr/local/bin/syncoid-runner`

_Importance: 5 · Confidence: 1_
