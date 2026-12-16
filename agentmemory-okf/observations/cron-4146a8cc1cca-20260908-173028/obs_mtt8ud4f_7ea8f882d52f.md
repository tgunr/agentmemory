---
type: CommandRun
title: List Himalaya email envelopes
description: Running himalaya envelope list with account default
resource: agentmemory://observation/obs_mtt8ud4f_7ea8f882d52f
tags: ["IMAP protocol", "himalaya CLI", "imap_client", "unsolicited response", "commandrun"]
timestamp: 2026-09-08T22:31:10.543423+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_173028
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI for the default account since 2026-09-08. The command returned no results in the table, despite several IMAP-related warnings regarding response rectification and unsolicited status updates.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-08
- The command returned an empty table for both the initial run and the retry
- IMAP warnings detected: imap_codec rectified missing text and imap_client received unsolicited HIGHESTMODSEQ 15416129
- IMAP client reported missing required UNSEEN OK untagged response

## Concepts
- IMAP protocol
- himalaya CLI
- imap_client
- unsolicited response

_Importance: 3 · Confidence: 1_
