---
type: CommandRun
title: List Himalaya mail envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtte7oqg_242bc55e7555
tags: ["IMAP protocol", "himalaya CLI", "email envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-09T01:01:30.227145+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_200052
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes received since 2026-09-08 using the himalaya CLI. The output shows several IMAP protocol warnings but results in an empty list of envelopes.

## Facts
- Command: himalaya envelope list --account default after 2026-09-08
- IMAP warnings detected regarding missing text rectification and unsolicited HIGHESTMODSEQ status
- The command returned a table header but no data rows

## Concepts
- IMAP protocol
- himalaya CLI
- email envelope
- imap_codec

_Importance: 3 · Confidence: 1_
