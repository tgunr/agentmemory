---
type: CommandRun
title: List email envelopes via Himalaya
description: Running himalaya envelope list for 2026-09-09
resource: agentmemory://observation/obs_mturhwlf_2117e75d99a2
tags: ["IMAP protocol", "CLI email client", "email envelope", "himalaya", "commandrun"]
timestamp: 2026-09-10T00:01:08.154165+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_190026
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes from the previous day using the himalaya CLI. The output shows several IMAP protocol warnings but successfully lists recent emails, including system alerts and monitoring notifications.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-09
- IMAP warnings detected regarding missing 'text' and unsolicited HIGHESTMODSEQ responses
- Retrieved 10 email entries from 2026-09-09
- Email subjects include technical alerts like "[tgunr/hermes-agent] Run failed" and Netdata Cloud monitoring reports

## Concepts
- IMAP protocol
- CLI email client
- email envelope
- himalaya

_Importance: 2 · Confidence: 1_
