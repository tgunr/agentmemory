---
type: CommandRun
title: List Himalaya envelopes
description: Checking mail envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtz1ttku_0be3ccd95625
tags: ["IMAP", "himalaya CLI", "imap_codec", "envelope list", "commandrun"]
timestamp: 2026-09-13T00:01:24.984737+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_190047
importance: 3
confidence: 1
---
# Summary

The user attempted to list mail envelopes from the default account since the previous day. While the command executed successfully, the IMAP client reported several warnings regarding response parsing and missing untagged responses.

## Facts
- Command: himalaya envelope list --account default after 2026-09-12
- IMAP warnings present: missing text in imap_codec and missing UNSEEN OK untagged response
- HIGHESTMODSEQ is 15435359
- The output table header is present but contains no rows

## Concepts
- IMAP
- himalaya CLI
- imap_codec
- envelope list

_Importance: 3 · Confidence: 1_
