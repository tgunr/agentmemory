---
type: CommandRun
title: Cron email check: VoIP.ms low balance and Sanoid/Syncoid warnings
description: Himalaya message read for accounts gmail and default via cron task 4146a8cc1cca
resource: agentmemory://observation/obs_my19vrcf_4b9a6638288d
tags: ["Himalaya CLI mail client", "Sanoid/Syncoid ZFS snapshot replication", "cron email monitoring", "VoIP.ms low balance notification", "commandrun"]
timestamp: 2026-12-24T08:01:14.031748+00:00
source: agentmemory
session_id: local-6d28e84bd29dc6163745b4d7600ae799f9b27eaee47ae21b1c7bcac7cc2e0b54
importance: 5
confidence: 1
---
# Summary

A cron job read two emails via the Himalaya mail client: a VoIP.ms low-balance notice for account 581289 at $9.21 and a Sanoid/Syncoid monitoring warning report. The sync report indicates inaccessible backup destinations and missing snapshots on several ZFS pools, which may signal broken replication needs investigation.

## Facts
- Command used /opt/homebrew/bin/himalaya message read --account gmail 114954 and --account default 370126; exit code 0
- Email 1 from VoIP.ms noreply@voip.ms to davec@polymicro.net dated Wed, 23 Dec 2026 09:39:47 -0500: account 581289 balance $9.21, below the $10 threshold; refill link https://voip.ms/payment
- Email 2 from root davec@carltontc.com to root@localhost dated Thu, 24 Dec 2026 00:00:34 -0600, subject "Sanoid/Syncoid Monitoring: Warnings", listing sync destination failures
- Sync warnings: root@syncoid.polymicro.net:data1/data, data1/repository, and data1/sources not accessible; no snapshots found on tank/alpha/media, tank/alpha/sites, and tank/dpool
- Output was truncated with head -30 and head -25 respectively

## Concepts
- Himalaya CLI mail client
- Sanoid/Syncoid ZFS snapshot replication
- cron email monitoring
- VoIP.ms low balance notification

_Importance: 5 · Confidence: 1_
