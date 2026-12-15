---
type: CommandRun
title: List Himalaya envelopes
description: Querying IMAP envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtvbvj37_fab59f5dc293
tags: ["IMAP", "himalaya CLI", "imap_codec", "envelope list", "commandrun"]
timestamp: 2026-09-10T09:31:36.157632+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_043057
importance: 2
confidence: 1
---
# Summary

The user attempted to list mail envelopes from the default account since 2026-09-09. The command executed successfully but returned several IMAP codec and task resolver warnings.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-09
- Output contains IMAP warnings regarding missing text and untagged status responses
- HIGHESTMODSEQ is 15422657
- The list table was initialized but contains no data rows in the snippet

## Concepts
- IMAP
- himalaya CLI
- imap_codec
- envelope list

_Importance: 2 · Confidence: 1_
