---
type: discovery
title: Syncoid backup logs show massive CRITICAL error counts and active zfs destroy failure
description: SSH diagnostic on pve host checking /var/log/syncoid
resource: agentmemory://observation/obs_mtoirko4_1c6cdb95dca8
tags: ["syncoid backup failures", "ZFS snapshot destroy", "mbuffer environment", "backup monitoring", "discovery"]
timestamp: 2026-09-05T15:10:05.662370+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 7
confidence: 1
---
# Summary

Diagnostic SSH run on the Proxmox host revealed widespread syncoid backup failures: CRITICAL counts in the tens of thousands to millions across datasets, with a live run failing a zfs destroy of a stale snapshot (snapshot name not found) and an mbuffer HOME env warning. This indicates chronic backup/snapshot hygiene problems rather than a one-off failure.

## Facts
- media.log has 139,620 CRITICAL errors in last 30 days; dpool.log has 1,203,150; sources.log has 7,489
- Current media.log run sending incremental alpha/media/videos (~2.6 GB) from 2023-04-12 snapshot to tank/alpha/media/videos
- mbuffer warning: HOME environment variable not set, unable to find defaults file
- zfs destroy 'tank/alpha/media/videos'@syncoid_pve_2026-09-05_01:45:59-GMT-05:00 failed: 256 — "could not find any snapshots to destroy; check snapshot names"
- media.log last CRITICAL errors at lines 1048808 and 1048829
- Numerous per-dataset logs (ai, 3cl, data, windows, etc.) each have thousands of CRITICAL entries in last 30 days

## Concepts
- syncoid backup failures
- ZFS snapshot destroy
- mbuffer environment
- backup monitoring

## Files
- `/var/log/syncoid/alpha/media.log`
- `/var/log/syncoid/dpool.log`
- `/var/log/syncoid/alpha/sources.log`

_Importance: 7 · Confidence: 1_
