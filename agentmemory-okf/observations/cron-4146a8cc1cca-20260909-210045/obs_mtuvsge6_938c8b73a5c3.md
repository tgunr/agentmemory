---
type: CommandRun
title: List Himalaya envelopes
description: Running imap-based envelope list command
resource: agentmemory://observation/obs_mtuvsge6_938c8b73a5c3
tags: ["IMAP protocol", "envelope list", "imap_client", "commandrun"]
timestamp: 2026-09-10T02:01:18.839469+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_210045
importance: 2
confidence: 1
---
# Summary

The user attempted to list mail envelopes for a specific date using the himalaya CLI. The output shows several IMAP protocol warnings but successfully displays the table header for the envelope list.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-10
- IMAP warnings present regarding missing text in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15420971

## Concepts
- IMAP protocol
- envelope list
- imap_client

_Importance: 2 · Confidence: 1_
