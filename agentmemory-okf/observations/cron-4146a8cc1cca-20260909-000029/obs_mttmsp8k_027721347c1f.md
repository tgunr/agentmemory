---
type: CommandRun
title: List Himalaya envelopes
description: Querying email messages via himalaya CLI
resource: agentmemory://observation/obs_mttmsp8k_027721347c1f
tags: ["IMAP protocol", "CLI email client", "himalaya", "commandrun"]
timestamp: 2026-09-09T05:01:47.579947+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_000029
importance: 2
confidence: 1
---
# Summary

The user ran a command to list recent email envelopes using the himalaya tool. The output shows a list of subject lines, senders, and dates, alongside some IMAP protocol warnings.

## Facts
- Command executed: himalaya envelope list --account default --page-size 20
- IMAP client warnings observed regarding unsolicited HIGHESTMODSEQ and missing UNSEEN OK responses
- Retrieved 20 recent email envelopes with IDs ranging from 112101 to 112129

## Concepts
- IMAP protocol
- CLI email client
- himalaya

_Importance: 2 · Confidence: 1_
