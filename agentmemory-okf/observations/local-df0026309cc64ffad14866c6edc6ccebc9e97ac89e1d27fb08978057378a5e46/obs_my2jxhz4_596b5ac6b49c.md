---
type: CommandRun
title: Himalaya email envelope list command executed
description: Listed 20 recent emails from default INBOX account
resource: agentmemory://observation/obs_my2jxhz4_596b5ac6b49c
tags: ["himalaya email CLI", "IMAP envelope listing", "cron job notifications", "syncoid-runner", "commandrun"]
timestamp: 2026-12-25T05:30:17.536652+00:00
source: agentmemory
session_id: local-df0026309cc64ffad14866c6edc6ccebc9e97ac89e1d27fb08978057378a5e46
importance: 3
confidence: 1
---
# Summary

A terminal command executed himalaya to list 20 recent email envelopes from the default INBOX account. The command completed successfully in 1.8 seconds, displaying a mix of personal emails, commercial messages, and automated cron job notifications from syncoid-runner cleanup jobs on a Proxmox system.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -m INBOX -s 20 -w 200 2>& | tail -30
- Tool: terminal, duration 1784ms, status ok, no error
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Latest email: USAA Bank Card Added to Apple Pay, 2026-12-25 04:36+00:00, 40.77 KiB
- Multiple cron syncoid-runner cleanup emails from davec@carltontc.com for datasets dpool, rpool/ROOT/pve-1, alpha/documentation, beta/zips, alpha/www, beta/3cl
- Other senders include Instagram, ConservativeSense.com, Houston Chronicle, ROCKLER, Apple, Etsy Sellers, Northridge Recommendation Posts

## Concepts
- himalaya email CLI
- IMAP envelope listing
- cron job notifications
- syncoid-runner

_Importance: 3 · Confidence: 1_
