---
type: CommandRun
title: List email envelopes via Himalaya CLI
description: Checking IMAP mail for system alerts
resource: agentmemory://observation/obs_mtxbnjhf_9ab472a5abb1
tags: ["IMAP", "himalaya cli", "system monitoring", "Netdata", "envelope listing", "commandrun"]
timestamp: 2026-09-11T19:00:55.775698+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_140028
importance: 5
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the Himalaya CLI. The output revealed a critical system warning from Netdata Cloud regarding high memory utilization on 'pve'.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-11
- Found one email with ID 112186
- Email subject: "Raised to Warning, System memory utilization = 90.3%, on pve"
- Email sender: Netdata Cloud
- IMAP client logged several warnings regarding missing text and unsolicited HIGHESTMODSEQ responses

## Concepts
- IMAP
- himalaya cli
- system monitoring
- Netdata
- envelope listing

_Importance: 5 · Confidence: 1_
