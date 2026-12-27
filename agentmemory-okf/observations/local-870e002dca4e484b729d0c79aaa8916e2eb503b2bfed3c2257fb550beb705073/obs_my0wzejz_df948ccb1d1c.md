---
type: CommandRun
title: List recent email envelopes via himalaya
description: Checked himalaya v2.1.0 and fetched 15 most recent inbox messages
resource: agentmemory://observation/obs_my0wzejz_df948ccb1d1c
tags: ["email CLI", "himalaya", "IMAP inbox", "commandrun"]
timestamp: 2026-12-24T02:00:09.071908+00:00
source: agentmemory
session_id: local-870e002dca4e484b729d0c79aaa8916e2eb503b2bfed3c2257fb550beb705073
importance: 2
confidence: 1
---
# Summary

Ran himalaya to confirm installation version and fetch the latest 15 inbox envelopes. Output returned successfully with a mix of marketing, forum, and cron notification emails; no errors occurred.

## Facts
- himalaya v2.1.0 (macos aarch64) with smtp, imap, jmap, gmail, maildir backends
- Retrieved 15 envelopes; newest ID 370121 from ACME DOLL dated 2026-12-24 00:32 UTC
- Senders include ACME DOLL, Beamer/Softorino, Houston Chronicle, Robinhood, USAA, Cornell Lab, Onefinity CNC Forum, TSC Store Card, Ezee Fiber, Setapp, ROCKLER, Military Star, and cron notices from davec@carltontc.com
- No unread/flag indicators present in FLAGS column for listed messages

## Concepts
- email CLI
- himalaya
- IMAP inbox

_Importance: 2 · Confidence: 1_
