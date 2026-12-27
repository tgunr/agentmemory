---
type: CommandRun
title: Himalaya email sender analysis for recent mail
description: Counted envelope senders after 2026-12-22 across default and gmail accounts
resource: agentmemory://observation/obs_my19v3sk_9f1fc0fac80d
tags: ["himalaya mail client", "email envelope search", "sender aggregation", "cron automation", "commandrun"]
timestamp: 2026-12-24T08:00:43.508856+00:00
source: agentmemory
session_id: local-6d28e84bd29dc6163745b4d7600ae799f9b27eaee47ae21b1c7bcac7cc2e0b54
importance: 3
confidence: 1
---
# Summary

A cron-triggered terminal command used the himalaya mail client to scan recent envelope senders in two accounts and aggregate them by frequency. The output shows personal email traffic dominated by davec@carltontc.com and davec@mac.com, with dozens of one-off senders from newsletters, services, and local contacts. This helps identify the most active mail sources and any notable spikes.

## Facts
- Command ran /opt/homebrew/bin/himalaya envelope search for accounts "default" and "gmail" with filter "after 2026-12-22"
- default account top senders: davec@carltontc.com (17), X (7), support@filefinity.com (5), root (4), USAA (2), The Halo Team (2), The 713 Evening | Houston Chronicle (2)
- gmail account top senders: davec@mac.com (19), Quora Digest (5), Atomm (2), followed by many single-occurrence senders
- Command completed successfully with exit code 0 in about 2.4 seconds

## Concepts
- himalaya mail client
- email envelope search
- sender aggregation
- cron automation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
