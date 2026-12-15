---
type: CommandRun
title: Audit ZFS datasets and syncoid-runner logic
description: Cross-referencing configuration blocks with actual ZFS datasets and inspecting runner arguments
resource: agentmemory://observation/obs_mvtm35bu_459e702baa3a
tags: ["ZFS datasets", "cron job generation", "configuration auditing", "syncoid", "commandrun"]
timestamp: 2026-10-29T14:01:20.054482+00:00
source: agentmemory
session_id: local-09876df4a88c5b9dfba8b1b47f3088057f950b91426018d01ae7dc74f61ede38
importance: 6
confidence: 1
---
# Summary

The command audited the existence of ZFS datasets defined in the syncoid configuration and inspected the implementation of cron generation logic in the runner. This reveals a mismatch between the intended configuration and the actual ZFS state, and confirms how the `--force` flag affects automation.

## Facts
- Multiple datasets in /root/syncoid/syncoid.conf are marked as MISSING (e.g., alpha/archive, alpha/debian, alpha/iphoto, beta/data, and various template pools).
- The syncoid-runner script supports --generate-cron and --force flags.
- In syncoid-runner, --force allows cron generation even if the config file hasn't changed (should_generate = args.force).

## Concepts
- ZFS datasets
- cron job generation
- configuration auditing
- syncoid

## Files
- `/root/syncoid/syncoid.conf`
- `/usr/local/bin/syncoid-runner`

_Importance: 6 · Confidence: 1_
