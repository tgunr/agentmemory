---
type: CommandRun
title: List Himalaya email envelopes
description: Querying Himalaya CLI for recent email envelopes
resource: agentmemory://observation/obs_mttoxh1y_14a5d0201095
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-09T06:01:29.484102+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_010039
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes from the default account starting from the previous day. The command executed successfully but produced several IMAP-related warnings and an empty table structure.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-08
- Output contained IMAP protocol warnings regarding missing text and untagged responses
- HIGHESTMODSEQ is 15416530
- The command returned a table header for ID, FLAGS, SUBJECT, FROM, and DATE, but no rows were populated in the tail output

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_codec

_Importance: 2 · Confidence: 1_
