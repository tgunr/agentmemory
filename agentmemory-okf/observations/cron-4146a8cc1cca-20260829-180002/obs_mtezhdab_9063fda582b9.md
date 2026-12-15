---
type: CommandRun
title: List email envelopes using himalaya
description: Retrieving recent emails for the current date via CLI
resource: agentmemory://observation/obs_mtezhdab_9063fda582b9
tags: ["IMAP protocol", "CLI email client", "himalaya", "imap_client warnings", "commandrun"]
timestamp: 2026-08-29T23:00:21.247575+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_180002
importance: 2
confidence: 1
---
# Summary

The user listed recent email envelopes using the himalaya CLI tool. The output shows both IMAP client warnings and a table of recent email subjects, senders, and dates.

## Facts
- Command executed: himalaya envelope list --account default date 2026-08-29
- The output contains IMAP warnings regarding missing text and unsolicited status responses (HIGHESTMODSEQ).
- Recent emails include notifications about "Run failed: Install & Update E2E - main (8630981)" from Dave Carlton.
- Email IDs retrieved range from 111921 to 111928.

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- imap_client warnings

_Importance: 2 · Confidence: 1_
