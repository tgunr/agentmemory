---
type: CommandRun
title: Read cron error emails about ZFS snapshot cleanup failures
description: himalaya read messages 370002 and 370001 from INBOX
resource: agentmemory://observation/obs_mxz909r1_7d3ca349b04e
tags: ["ZFS snapshot cleanup", "syncoid", "cron email monitoring", "himalaya email client", "commandrun"]
timestamp: 2026-12-22T22:01:12.541864+00:00
source: agentmemory
session_id: local-8e8dfa7eba9082c4515b24dc6b46fcc20f68061486c8b93f415e45fb4464e1bd
importance: 4
confidence: 1
---
# Summary

A terminal command read two cron error emails from the INBOX using himalaya. Both emails document failed syncoid-runner cleanup jobs for ZFS datasets beta/3cl and alpha/www, where snapshot destruction failed because the named snapshots could not be found. This indicates a mismatch between expected and actual ZFS snapshot names during automated cleanup on 2026-12-22.

## Facts
- Command read emails 370002 and 370001 via /opt/homebrew/bin/himalaya message read --account default -m INBOX
- Email 370002: Cron job /usr/local/bin/syncoid-runner --cleanup --dataset beta/3cl reported snapshot deletion errors
- Email 370001: Cron job /usr/local/bin/syncoid-runner --cleanup --dataset alpha/www reported snapshot deletion errors
- All errors state: "could not find any snapshots to destroy; check snapshot names"
- Affected ZFS datasets under pool data1: data, repository, sources
- Snapshot naming patterns include syncoid_pve_* and autosnap_*_hourly
- Command exit code 0, no error returned

## Concepts
- ZFS snapshot cleanup
- syncoid
- cron email monitoring
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`
- `/usr/local/bin/syncoid-runner`

_Importance: 4 · Confidence: 1_
