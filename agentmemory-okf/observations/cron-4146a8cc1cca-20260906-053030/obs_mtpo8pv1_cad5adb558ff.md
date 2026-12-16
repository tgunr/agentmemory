---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtpo8pv1_cad5adb558ff
tags: ["IMAP protocol", "CLI envelope listing", "himalaya mail client", "commandrun"]
timestamp: 2026-09-06T10:31:09.796886+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_053030
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for the default account starting from 2026-09-06. The command executed successfully but returned no email entries, accompanied by several IMAP protocol warnings during the connection.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-06
- Output contains IMAP warnings regarding missing text and untagged status responses
- The command returned an empty table for the specified date
- HIGHESTMODSEQ is 15405816

## Concepts
- IMAP protocol
- CLI envelope listing
- himalaya mail client

_Importance: 2 · Confidence: 1_
