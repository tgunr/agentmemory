---
type: CommandRun
title: List Himalaya mail envelopes
description: Querying imap envelopes via terminal
resource: agentmemory://observation/obs_mtx8fnme_3e8efaabd252
tags: ["IMAP", "email client", "himalaya cli", "imap_codec", "commandrun"]
timestamp: 2026-09-11T17:30:49.041184+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_123016
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI for the default account. The command returned several IMAP codec and client warnings but successfully reached the table header for the envelope list.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-11
- IMAP warnings present regarding missing text in response and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15429721

## Concepts
- IMAP
- email client
- himalaya cli
- imap_codec

_Importance: 2 · Confidence: 1_
