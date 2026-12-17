---
type: CommandRun
title: List Himalaya envelopes
description: Running command to list envelopes after 2026-09-06
resource: agentmemory://observation/obs_mtoxgmdd_9be8b3c8f7a1
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "envelope management", "commandrun"]
timestamp: 2026-09-05T22:01:28.893203+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_170041
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI for a specific date range. The command executed successfully but returned no results, accompanied by several IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-06
- The command returned an empty list/table header
- IMAP warnings occurred regarding imap_codec and missing UNSEEN OK untagged responses
- HIGHESTMODSEQ is 15404630

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- envelope management

_Importance: 2 · Confidence: 1_
