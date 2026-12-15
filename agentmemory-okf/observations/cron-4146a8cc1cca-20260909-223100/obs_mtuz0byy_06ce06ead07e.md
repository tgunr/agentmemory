---
type: CommandRun
title: List Himalaya mail envelopes
description: Running himalaya envelope list for the default account
resource: agentmemory://observation/obs_mtuz0byy_06ce06ead07e
tags: ["IMAP protocol", "CLI mail client", "himalaya", "commandrun"]
timestamp: 2026-09-10T03:31:25.208131+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_223100
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes for a specific date using the himalaya CLI. The output includes several IMAP protocol warnings but provides the table structure for the mail list.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-10
- Output contains IMAP codec and client warnings regarding missing text and unsolicited responses
- HIGHESTMODSEQ is 15420971
- The command output header shows fields: ID, FLAGS, SUBJECT, FROM, DATE

## Concepts
- IMAP protocol
- CLI mail client
- himalaya

_Importance: 2 · Confidence: 1_
