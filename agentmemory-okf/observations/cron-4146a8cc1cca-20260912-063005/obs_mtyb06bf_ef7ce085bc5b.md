---
type: CommandRun
title: List IMAP email envelopes
description: Using himalaya CLI to fetch recent emails
resource: agentmemory://observation/obs_mtyb06bf_ef7ce085bc5b
tags: ["IMAP protocol", "email envelope", "monitoring alerts", "Netdata Cloud", "commandrun"]
timestamp: 2026-09-12T11:30:31.794875+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_063005
importance: 3
confidence: 1
---
# Summary

The user listed recent email envelopes using the himalaya CLI. The output shows critical and warning alerts from Netdata Cloud regarding web log error rates, alongside some IMAP protocol warnings.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-12
- Contains several Netdata Cloud alerts regarding Web log status on pve
- IMAP client logs show warnings regarding missing text rectification and unsolicited HIGHESTMODSEQ responses

## Concepts
- IMAP protocol
- email envelope
- monitoring alerts
- Netdata Cloud

_Importance: 3 · Confidence: 1_
