---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes from the default account
resource: agentmemory://observation/obs_mty2g9wz_44c65667d6d4
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-12T07:31:06.407564+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_023025
importance: 2
confidence: 1
---
# Summary

The user attempted to list recent email envelopes using the himalaya CLI. The command produced several IMAP protocol warnings but successfully initialized the output table structure.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-11
- Output includes IMAP warnings regarding missing text and unsolicited status responses
- HIGHESTMODSEQ detected is 15432163
- The command returned a partially empty table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_codec

_Importance: 2 · Confidence: 1_
