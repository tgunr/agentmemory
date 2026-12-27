---
type: CommandRun
title: Read cron emails showing ZFS snapshot cleanup failures
description: himalaya read messages 370123 and 370122 via terminal
resource: agentmemory://observation/obs_my1c0beg_5605c5650ed4
tags: ["ZFS snapshot cleanup", "syncoid", "cron job", "himalaya email client", "commandrun"]
timestamp: 2026-12-24T09:00:45.880550+00:00
source: agentmemory
session_id: local-7f067bb65a060b0c223ea3fd0fbbe43cec1b1e9fd62c8deeb43879105f1b09b5
importance: 5
confidence: 1
---
# Summary

A terminal command read two cron notification emails via himalaya. Both report that the syncoid-runner cleanup cron job failed to destroy ZFS snapshots because the named snapshots do not exist, affecting datasets rpool/ROOT/pve-1 and dpool under data1. This indicates a snapshot cleanup timing or naming mismatch in the ZFS replication workflow.

## Facts
- Command read two cron daemon emails via /opt/homebrew/bin/himalaya message read --account default
- Message 370123: cron job /usr/local/bin/syncoid-runner --cleanup --dataset rpool/ROOT/pve-1, errors deleting snapshots on data1/data and data1/repository
- Message 370122: cron job /usr/local/bin/syncoid-runner --cleanup --dataset dpool, errors deleting snapshots on data1/data
- Recurring error: "could not find any snapshots to destroy; check snapshot names" for autosnap_ and syncoid_pve_ snapshots dated Dec 23-24, 2026
- Exit code 0, duration 1975ms, status ok, no error message

## Concepts
- ZFS snapshot cleanup
- syncoid
- cron job
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
