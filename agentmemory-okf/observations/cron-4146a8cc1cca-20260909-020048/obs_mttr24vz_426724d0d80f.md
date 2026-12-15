---
type: CommandRun
title: List Himalaya email envelopes
description: Checking recent email messages via himalaya CLI
resource: agentmemory://observation/obs_mttr24vz_426724d0d80f
tags: ["IMAP protocol", "himalaya CLI", "imap_codec", "email client", "commandrun"]
timestamp: 2026-09-09T07:01:06.218085+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_020048
importance: 2
confidence: 1
---
# Summary

The user ran the himalaya CLI to list email envelopes for the default account. The command returned several IMAP protocol warnings related to response rectification and missing UNSEEN status, though it successfully printed the table header.

## Facts
- Command executed: himalaya envelope list --account default
- IMAP warnings detected regarding missing text and unsolicited HIGHESTMODSEQ status
- Output shows an empty or partially loaded table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya CLI
- imap_codec
- email client

_Importance: 2 · Confidence: 1_
