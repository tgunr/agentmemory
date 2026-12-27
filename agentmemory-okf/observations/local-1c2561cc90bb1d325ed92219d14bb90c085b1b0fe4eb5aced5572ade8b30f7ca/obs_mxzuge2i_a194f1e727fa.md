---
type: CommandRun
title: Read Sanoid/Syncoid warnings email via Himalaya
description: Cron job read message 370019 from the default mail account and displayed the first 30 lines.
resource: agentmemory://observation/obs_mxzuge2i_a194f1e727fa
tags: ["Sanoid/Syncoid monitoring", "ZFS snapshots", "Himalaya email CLI", "commandrun"]
timestamp: 2026-12-23T08:01:36.570430+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 3
confidence: 1
---
# Summary

A cron-triggered terminal command read message 370019 from the default Himalaya mail account and displayed the email header and first 30 lines. The message reports Sanoid/Syncoid warnings on pve, including inaccessible data/repository/sources destinations and missing snapshots on several backup destinations.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 370019 2>&1 | sed -n '1,30p'
- Command exited with code 0 and no error.
- Email date: Wed, 23 Dec 2026 00:00:35 -0600
- From root <davec@carltontc.com> to root@localhost, subject Sanoid/Syncoid Monitoring: Warnings
- Warnings Found on pve: destination root@syncoid.polymicro.net:data1/data not accessible; no snapshots found on destination tank/alpha/media; root@syncoid.polymicro.net:data1/repository not accessible; no snapshots found on destination tank/alpha/sites; root@syncoid.polymicro.net:data1/sources not accessible; no snapshots found on destination tank/dpool

## Concepts
- Sanoid/Syncoid monitoring
- ZFS snapshots
- Himalaya email CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
