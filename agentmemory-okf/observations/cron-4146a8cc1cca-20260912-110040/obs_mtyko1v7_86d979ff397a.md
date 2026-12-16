---
type: CommandRun
title: List email envelopes via Himalaya
description: Running himalaya envelope list for current date
resource: agentmemory://observation/obs_mtyko1v7_86d979ff397a
tags: ["IMAP protocol", "CLI email client", "email envelope", "himalaya", "commandrun"]
timestamp: 2026-09-12T16:01:02.316853+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_110040
importance: 3
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes using the Himalaya CLI. The output shows various emails and some IMAP protocol warnings during the connection/selection process.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-12
- IMAP client warnings detected regarding missing text in responses and unsolicited HIGHESTMODSEQ status
- Retrieved several recent emails including security alerts, netdata cloud notifications, and automated task failures
- Email ID 112198 indicates a failed run for [tgunr/hermes-agent] Install & Update E2E

## Concepts
- IMAP protocol
- CLI email client
- email envelope
- himalaya

## Files
- `none`

_Importance: 3 · Confidence: 1_
