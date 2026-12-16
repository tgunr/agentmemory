---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtt8u3wz_2a6c00cb94af
tags: ["IMAP protocol", "himalaya CLI", "imap_client", "email envelope", "commandrun"]
timestamp: 2026-09-08T22:30:58.633117+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_173028
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI for the default account. While the command executed successfully, the IMAP client logged several warnings regarding response rectification and unsolicited status updates.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-08
- IMAP warnings encountered: imap_codec rectified missing text and received unsolicited HIGHESTMODSEQ
- IMAP client reported missing required UNSEEN OK untagged response
- The command output header shows columns: ID, FLAGS, SUBJECT, FROM, DATE

## Concepts
- IMAP protocol
- himalaya CLI
- imap_client
- email envelope

_Importance: 3 · Confidence: 1_
