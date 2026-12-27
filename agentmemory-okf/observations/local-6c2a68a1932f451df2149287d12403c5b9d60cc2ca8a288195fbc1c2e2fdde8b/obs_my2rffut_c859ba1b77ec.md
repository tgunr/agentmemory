---
type: CommandRun
title: List email envelopes with himalaya mail client
description: Ran himalaya envelope list to view recent emails
resource: agentmemory://observation/obs_my2rffut_c859ba1b77ec
tags: ["himalaya email client", "cron syncoid-runner ZFS replication", "mail envelope listing", "commandrun"]
timestamp: 2026-12-25T09:00:11.909211+00:00
source: agentmemory
session_id: local-6c2a68a1932f451df2149287d12403c5b9d60cc2ca8a288195fbc1c2e2fdde8b
importance: 4
confidence: 1
---
# Summary

The agent ran the himalaya CLI to list email envelopes from the default account. The output shows recent mail dominated by ZFS replication (syncoid) cron job notifications and system monitoring alerts, plus personal and marketing emails. This confirms the mail client is functional and surfaces automated system health messages.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 piped to head -60
- Command completed successfully in 1403 ms with no errors
- Output is a table of 25 emails with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Recent emails include Sanoid/Syncoid monitoring alerts and cron syncoid-runner notifications for datasets dpool, rpool/ROOT/pve-1, alpha/documentation, beta/zips, alpha/www
- Other senders include USAA, Instagram, ConservativeSense.com, Houston Chronicle, ROCKLER, Etsy Sellers, Ruben
- Task ID: cron:4146a8cc1cca:c8475a2fd8eb48ada2e36f6856aaf6c4

## Concepts
- himalaya email client
- cron syncoid-runner ZFS replication
- mail envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
