---
type: CommandRun
title: List email envelopes via himalaya
description: Retrieving recent email messages using the himalaya CLI
resource: agentmemory://observation/obs_mtz1u1gb_e107131f46ca
tags: ["IMAP protocol", "CLI email client", "imap_client::tasks", "himalaya", "commandrun"]
timestamp: 2026-09-13T00:01:35.187234+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_190047
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the most recent email envelopes using the himalaya CLI. The output displays a table of messages and reveals some IMAP protocol warnings in the stderr/stdout stream.

## Facts
- Command used: himalaya envelope list --account default
- IMAP client logs show warnings regarding unsolicited HIGHESTMODSEQ responses and missing UNSEEN OK untagged responses
- Recent emails include system alerts (Netdata Cloud), OpenAI billing/security notifications, and an E2E test failure report

## Concepts
- IMAP protocol
- CLI email client
- imap_client::tasks
- himalaya

_Importance: 2 · Confidence: 1_
