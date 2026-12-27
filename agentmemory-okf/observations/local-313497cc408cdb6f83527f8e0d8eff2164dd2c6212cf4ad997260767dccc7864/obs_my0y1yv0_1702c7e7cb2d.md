---
type: CommandRun
title: List recent emails via himalaya CLI
description: Checked default account inbox, 15 messages returned
resource: agentmemory://observation/obs_my0y1yv0_1702c7e7cb2d
tags: ["himalaya CLI", "email envelope listing", "syncoid-runner cron notifications", "commandrun"]
timestamp: 2026-12-24T02:30:08.316428+00:00
source: agentmemory
session_id: local-313497cc408cdb6f83527f8e0d8eff2164dd2c6212cf4ad997260767dccc7864
importance: 2
confidence: 1
---
# Summary

Ran himalaya to list the 15 most recent envelopes from the default mail account. Output shows a mix of automated cron syncoid-runner notifications for ZFS dataset syncs and promotional/newsletter emails. No action taken; routine inbox inspection.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya with imap/jmap/gmail/maildir support
- Default account envelope list returned 15 messages (IDs 370109-370123)
- Recent messages include cron syncoid-runner notifications from davec@carltontc.com for datasets rpool/ROOT/pve-1, dpool, alpha/documentation, beta/zips
- Other messages include marketing/newsletter emails (ACME DOLL, Beamer, Softorino, Houston Chronicle, Robinhood, USAA, Cornell Bird Academy, Ezee Fiber, Setapp, TSC Store Card) and a Onefinity CNC Forum summary
- Command completed successfully with no errors

## Concepts
- himalaya CLI
- email envelope listing
- syncoid-runner cron notifications

_Importance: 2 · Confidence: 1_
