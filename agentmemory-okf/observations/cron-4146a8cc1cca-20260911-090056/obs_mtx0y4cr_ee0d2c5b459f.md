---
type: CommandRun
title: List Himalaya envelopes
description: Running himalaya envelope list for the default account
resource: agentmemory://observation/obs_mtx0y4cr_ee0d2c5b459f
tags: ["IMAP protocol", "email envelope", "CLI", "himalaya", "commandrun"]
timestamp: 2026-09-11T14:01:13.604468+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_090056
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. The command executed successfully but produced several IMAP protocol warnings and returned no envelope data in the table.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-11
- Output contains IMAP warnings regarding missing text in response and unsolicited status (HIGHESTMODSEQ)
- The command returned an empty table header for the envelope list

## Concepts
- IMAP protocol
- email envelope
- CLI
- himalaya

_Importance: 2 · Confidence: 1_
