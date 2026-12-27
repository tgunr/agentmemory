---
type: CommandRun
title: Syncoid cleanup cron emails show ZFS snapshot deletion failures
description: Read iCloud messages 370270 and 370271 via himalaya CLI
resource: agentmemory://observation/obs_my3sybdg_48cb9cc0c7fb
tags: ["ZFS snapshot cleanup", "syncoid", "cron job error monitoring", "himalaya email client", "commandrun"]
timestamp: 2026-12-26T02:30:38.356365+00:00
source: agentmemory
session_id: local-5e7a988530450fb04763acfd0e4f0a75396ea98cd6163a8d83ecc71f47fad983
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to read two iCloud emails via the himalaya CLI. Both emails are cron reports from root@pve showing that the syncoid-runner --cleanup job failed to delete ZFS snapshots because the snapshot names could not be found. This indicates a mismatch between expected and actual snapshot naming on datasets under data1 in pools rpool/ROOT/pve-1 and dpool.

## Facts
- Terminal command read emails 370270 and 370271 using /opt/homebrew/bin/himalaya account default
- Email 370270 subject: Cron <root@pve> /usr/local/bin/syncoid-runner --cleanup --dataset rpool/ROOT/pve-1
- Email 370271 subject: Cron <root@pve> /usr/local/bin/syncoid-runner --cleanup --dataset dpool
- Multiple errors: "could not find any snapshots to destroy; check snapshot names" for datasets data1/data, data1/repository, data1/sources
- Affected snapshot patterns include syncoid_pve_YYYY-MM-DD_HH:MM:SS-GMT00:00 and autosnap_YYYY-MM-DD_HH_daily/hourly
- Command completed successfully (is_error: false, status: ok, duration_ms: 2680)
- Tool call ID: call_fd74988f6b9189968431eb31, task ID: cron:4146a8cc1cca:1b8b322652e64d44ac6a9b81d9b363c9

## Concepts
- ZFS snapshot cleanup
- syncoid
- cron job error monitoring
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
