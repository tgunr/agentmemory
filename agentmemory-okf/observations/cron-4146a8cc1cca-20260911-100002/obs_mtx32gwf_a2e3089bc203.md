---
type: CommandRun
title: List Himalaya mail envelopes
description: Executing himalaya envelope list for the default account
resource: agentmemory://observation/obs_mtx32gwf_a2e3089bc203
tags: ["IMAP protocol", "MODSEQ", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-11T15:00:35.724490+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_100002
importance: 2
confidence: 1
---
# Summary

The user attempted to list mail envelopes for a specific date using the himalaya CLI. The command returned several IMAP protocol warnings but successfully produced the table header, though no actual mail entries were listed in the provided snippet.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-11
- Output contains IMAP warnings regarding missing text and untagged responses
- The highest MODSEQ is 15428937
- The command produced an empty table structure for the specified date

## Concepts
- IMAP protocol
- MODSEQ
- himalaya CLI
- imap_codec

_Importance: 2 · Confidence: 1_
