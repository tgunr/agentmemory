---
type: CommandRun
title: List Himalaya mail envelopes
description: Querying imap envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtv8nyfn_f97beeb43079
tags: ["IMAP protocol", "mail envelope", "imap_codec", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-10T08:01:43.951891+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_030046
importance: 3
confidence: 1
---
# Summary

The user attempted to list mail envelopes from the default account created after 2026-09-09. The command produced several IMAP codec and client warnings but returned an empty list of envelopes.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-09
- IMAP warnings detected regarding missing text and untagged status responses
- HIGHESTMODSEQ is 15421033
- The command returned an empty table header for the mail envelopes

## Concepts
- IMAP protocol
- mail envelope
- imap_codec
- HIGHESTMODSEQ

_Importance: 3 · Confidence: 1_
