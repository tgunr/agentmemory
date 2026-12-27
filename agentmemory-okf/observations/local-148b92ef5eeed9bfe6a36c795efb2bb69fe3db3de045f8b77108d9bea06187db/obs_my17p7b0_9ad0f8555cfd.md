---
type: CommandRun
title: Check himalaya version and list recent mail envelopes
description: Terminal command ran himalaya --version and envelope list on the default account
resource: agentmemory://observation/obs_my17p7b0_9ad0f8555cfd
tags: ["himalaya CLI", "mail envelope listing", "SMTP/IMAP/JMAP", "Sanoid/Syncoid monitoring", "syncoid-runner cron", "commandrun"]
timestamp: 2026-12-24T07:00:08.892395+00:00
source: agentmemory
session_id: local-148b92ef5eeed9bfe6a36c795efb2bb69fe3db3de045f8b77108d9bea06187db
importance: 2
confidence: 1
---
# Summary

The agent verified the installed himalaya mail CLI version and listed the five most recent envelopes on the default account. The inbox is dominated by Sanoid/Syncoid monitoring alerts and cron syncoid-runner output, which may be relevant to system health checks.

## Facts
- himalaya v2.1.0 with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir; build macos aarch64, git/rev unknown
- Envelope 370126: "Sanoid/Syncoid Monitoring: Warnings" from root, 2026-12-24 00:00-06:00, 8.85 KiB
- Envelope 370125: "Sanoid/Syncoid Monitoring: Critical Issues" from root, 2026-12-24 00:00-06:00, 8.41 KiB
- Envelope 370124: "The creatives behind the work" from Affinity, 2026-12-24 05:21+00:00, 57 KiB
- Envelope 370123: Cron <root@pve> /usr/local/bin/syncoid-runner --cleanup --dataset rpool/ROOT/pve-1 from davec@carltontc.com, 2026-12-23 20:00-06:00, 12.25 KiB
- Envelope 370122: Cron <root@pve> /usr/local/bin/syncoid-runner --cleanup --dataset dpool from davec@carltontc.com, 2026-12-23 20:00-06:00, 12.51 KiB

## Concepts
- himalaya CLI
- mail envelope listing
- SMTP/IMAP/JMAP
- Sanoid/Syncoid monitoring
- syncoid-runner cron

_Importance: 2 · Confidence: 1_
