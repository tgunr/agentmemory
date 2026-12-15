---
type: CommandRun
title: List Himalaya envelopes
description: Executing himalaya envelope list command for default account
resource: agentmemory://observation/obs_mtx0ylsh_d4d08d57abbd
tags: ["IMAP", "himalaya CLI", "envelope list", "imap_codec", "commandrun"]
timestamp: 2026-09-11T14:01:36.201088+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_090056
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the Himalaya CLI. While the command executed successfully, the IMAP client logged several warnings and returned an empty list of messages for the specified date.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-11
- Output contains IMAP warnings regarding missing text and unsolicited status responses
- HIGHESTMODSEQ is 15428292
- The command returned an empty table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP
- himalaya CLI
- envelope list
- imap_codec

_Importance: 3 · Confidence: 1_
