---
type: CommandRun
title: himalaya email envelope list (5 most recent)
description: Checked himalaya v2.1.0 and listed inbox from default account
resource: agentmemory://observation/obs_my0z4lsb_034a1fc6e1dd
tags: ["himalaya CLI", "email envelope listing", "syncoid cron notifications", "commandrun"]
timestamp: 2026-12-24T03:00:10.955087+00:00
source: agentmemory
session_id: local-b3131be7675fdd47ae9f9303df6e82ccc79685c9971012085e697baf5a95facf
importance: 2
confidence: 1
---
# Summary

Ran himalaya to verify the CLI version and list the 5 most recent inbox envelopes from the default account. Results include two syncoid cron job notifications and three promotional emails. No errors occurred.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya with imap/jmap/gmail/msgraph support
- Envelope 370123: Cron syncoid-runner --cleanup --dataset rpool/ROOT/pve-1 from davec@carltontc.com, 2026-12-23 20:00-06:00, 12.25 KiB
- Envelope 370122: Cron syncoid-runner --cleanup --dataset dpool from davec@carltontc.com, 2026-12-23 20:00-06:00, 12.51 KiB
- Envelope 370121: "Unwrap Your Christmas Gifts 🎁" from ACME DOLL, 2026-12-24 00:32+00:00, 106.66 KiB
- Envelope 370120: "this app makes you +50% productive." from Beamer for Mac, 2026-12-24 00:18+00:00, 85.85 KiB
- Envelope 370119: "this app makes you +50% productive." from Josh from Softorino Inc., 2026-12-24 00:15+00:00, 85.88 KiB

## Concepts
- himalaya CLI
- email envelope listing
- syncoid cron notifications

_Importance: 2 · Confidence: 1_
