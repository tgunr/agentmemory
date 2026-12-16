---
type: CommandRun
title: List Himalaya email envelopes
description: Executing himalaya CLI to inspect email inbox
resource: agentmemory://observation/obs_mtq7imk5_2a7eb03b4374
tags: ["IMAP protocol", "CLI email client", "himalaya", "imap_client", "commandrun"]
timestamp: 2026-09-06T19:30:44.778916+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_143028
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the most recent email envelopes using the Himalaya CLI. The output shows both functional email data and several IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default
- The output contains several warnings related to imap_codec and imap_client (unsolicited status and missing UNSEEN OK response)
- Recent emails include security alerts from Google, GitHub notifications, and Quora digests
- Email IDs range from 112076 to 112090 in the visible snippet

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- imap_client

_Importance: 2 · Confidence: 1_
