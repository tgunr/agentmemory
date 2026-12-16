---
type: CommandRun
title: List IMAP Inbox Envelopes
description: himalaya CLI command to retrieve recent emails
resource: agentmemory://observation/obs_mtxi3ruc_277607ce20a3
tags: ["IMAP", "CLI email client", "himalaya", "system monitoring alerts", "commandrun"]
timestamp: 2026-09-11T22:01:30.798202+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_170053
importance: 2
confidence: 1
---
# Summary

The user listed the most recent emails in the INBOX using the himalaya CLI. The output shows several system alerts, including an E2E test failure and high memory utilization warnings from Netdata Cloud.

## Facts
- Command executed: himalaya envelope list -f INBOX -a default date 2026-09-11
- Email ID 112189: [tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)
- Email ID 112188: Recovered, System memory utilization = 79.6%, on pve
- Email ID 112186: Raised to Warning, System memory utilization = 90.3%, on pve
- IMAP warnings encountered regarding missing text and unsolicited HIGHESTMODSEQ responses

## Concepts
- IMAP
- CLI email client
- himalaya
- system monitoring alerts

_Importance: 2 · Confidence: 1_
