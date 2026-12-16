---
type: CommandRun
title: List Himalaya email envelopes
description: Retrieving recent email messages via himalaya CLI
resource: agentmemory://observation/obs_mtekiwgz_f3dbc625c310
tags: ["IMAP protocol", "CLI email client", "himalaya", "envelope listing", "commandrun"]
timestamp: 2026-08-29T16:01:38.527227+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_110011
importance: 2
confidence: 1
---
# Summary

The user ran a command to list recent email envelopes using the Himalaya CLI. The output shows several recent emails and some IMAP protocol warnings from the underlying client.

## Facts
- Command executed: himalaya envelope list --account default after 2026-08-22
- Output contains a list of recent email envelopes with IDs, flags, subjects, senders, and dates.
- IMAP client warnings observed regarding missing 'text' in responses and unsolicited 'HIGHESTMODSEQ' statuses.
- Email ID 111924 contains a failure notification for [tgunr/hermes-agent] E2E tests.

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- envelope listing

_Importance: 2 · Confidence: 1_
