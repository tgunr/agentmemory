---
type: CommandRun
title: List Himalaya Envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtxtvqi6_68dba2582ea8
tags: ["IMAP protocol", "himalaya cli", "email envelopes", "commandrun"]
timestamp: 2026-09-12T03:31:11.208182+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_223047
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for the default account since 2026-09-11. The command execution was successful but returned no email entries in the resulting table, despite several IMAP codec and client warnings.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-11
- The output includes IMAP protocol warnings regarding missing text and unsolicited status responses
- The command returned an empty table structure for the requested timeframe

## Concepts
- IMAP protocol
- himalaya cli
- email envelopes

_Importance: 2 · Confidence: 1_
