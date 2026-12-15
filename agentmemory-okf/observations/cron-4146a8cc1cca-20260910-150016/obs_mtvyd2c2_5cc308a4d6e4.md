---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtvyd2c2_5cc308a4d6e4
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-10T20:01:05.801255+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_150016
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for the default account since 2026-09-10. The command executed successfully, though the IMAP client logged several warnings regarding protocol rectification and missing untagged responses.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-10
- Output contained IMAP protocol warnings regarding missing text and untagged responses
- HIGHESTMODSEQ is 15425043
- The command successfully returned an empty table structure for recent envelopes

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_codec

_Importance: 2 · Confidence: 1_
