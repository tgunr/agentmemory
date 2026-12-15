---
type: CommandRun
title: List Himalaya email envelopes
description: Executing himalaya envelope list for the default account
resource: agentmemory://observation/obs_mtvg4hm6_20ce576d5108
tags: ["IMAP protocol", "CLI email client", "imap_codec", "untagged response", "commandrun"]
timestamp: 2026-09-10T11:30:32.613947+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_063013
importance: 2
confidence: 1
---
# Summary

The user listed email envelopes using the Himalaya CLI. The output shows several IMAP protocol warnings related to untagged responses and codec rectification, but successfully displays a table of recent emails.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-10
- IMAP client warnings detected regarding missing text in imap_codec and missing UNSEEN OK untagged responses
- HIGHESTMODSEQ is 15423017
- Retrieved 3 sample email entries from 2026-09-10

## Concepts
- IMAP protocol
- CLI email client
- imap_codec
- untagged response

_Importance: 2 · Confidence: 1_
