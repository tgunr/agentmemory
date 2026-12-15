---
type: CommandRun
title: List Himalaya envelopes
description: Retrieving recent email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtqjbgga_8db0e2bbd7ff
tags: ["IMAP protocol", "email envelope", "himalaya cli", "imap_codec", "commandrun"]
timestamp: 2026-09-07T01:01:05.649065+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_200016
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for the default account since the current date. The command produced several IMAP protocol warnings but successfully returned the table structure for the envelope list.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-07
- IMAP warnings detected regarding missing text in response and unsolicited HIGHESTMODSEQ status
- The output contains a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- email envelope
- himalaya cli
- imap_codec

_Importance: 3 · Confidence: 1_
