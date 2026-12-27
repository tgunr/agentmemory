---
type: CommandRun
title: List recent email envelopes via himalaya
description: Default account, page size 60, output truncated
resource: agentmemory://observation/obs_my2m2sfz_15d818e51bf0
tags: ["email inbox triage", "himalaya CLI", "syncoid monitoring", "cron notifications", "commandrun"]
timestamp: 2026-12-25T06:30:23.615329+00:00
source: agentmemory
session_id: local-2db4eaf435a32300c7cd0754d82e3c2a34ce4414943758ffae9efd723a6e4053
importance: 2
confidence: 1
---
# Summary

A routine himalaya envelope listing of the default mail account returned the 60 most recent messages. The inbox is dominated by syncoid-runner cron reports and Sanoid/Syncoid monitoring alerts, alongside personal and promotional mail. Output was truncated before all 60 envelopes were shown.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60
- Completed in 1474ms with status ok, no errors
- Most recent envelopes dated 2026-12-24 to 2026-12-25
- IDs 370208 and 370207: Sanoid/Syncoid Monitoring (Critical Issues and Warnings) from root, 2026-12-25 00:00-06:00
- ID 370206: USAA Bank Card Added to Apple Pay, 2026-12-25 04:36 UTC
- ID 370205: Instagram notification (fred91471 and 8 others started following you)
- IDs 370203, 370202, 370199, 370198, 370193, 370192: cron emails from davec@carltontc.com for syncoid-runner cleanup across datasets dpool, rpool/ROOT/pve-1, alpha/documentation, beta/zips, alpha/www, beta/3cl
- ID 370201: Houston Chronicle "The most fascinating and controversial Houstonians"
- ID 370200: ROCKLER "Final Hours: Holiday Savings End Tonight"
- IDs 370197, 370195: Northridge Recommendation Posts (Schlotsky's, buyer beware)
- ID 370196: RE: Tomorrow from Ruben
- ID 370194: Etsy Sellers shop tips
- ID 370191: Apple subscription confirmed
- ID 370190: Merry Christmas Eve, Makers! (output truncated after this)

## Concepts
- email inbox triage
- himalaya CLI
- syncoid monitoring
- cron notifications

_Importance: 2 · Confidence: 1_
