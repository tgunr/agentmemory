---
type: CommandRun
title: List Himalaya email envelopes
description: Executing himalaya envelope list for account default
resource: agentmemory://observation/obs_mtt9wq18_f0bcd19f1245
tags: ["IMAP protocol", "CLI email client", "imap_codec", "unsolicited responses", "commandrun"]
timestamp: 2026-09-08T23:01:00.229941+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_180033
importance: 2
confidence: 1
---
# Summary

The user ran a command to list email envelopes via the himalaya CLI. The output shows both IMAP protocol warnings and a table of recent emails for the specified date.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-08
- IMAP client reported warnings regarding missing 'text' fields and unsolicited HIGHESTMODSEQ responses
- Retrieved 8 email envelopes with IDs ranging from 112112 to 112126
- Email subjects include news from Ground News, Maker Forums, and GitHub workflow failures

## Concepts
- IMAP protocol
- CLI email client
- imap_codec
- unsolicited responses

_Importance: 2 · Confidence: 1_
