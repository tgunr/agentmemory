---
type: CommandRun
title: List Himalaya envelopes
description: Executing himalaya envelope list command via terminal
resource: agentmemory://observation/obs_mtu62vgn_17f6fd588cfe
tags: ["IMAP protocol", "himalaya CLI", "envelope list", "imap_codec", "commandrun"]
timestamp: 2026-09-09T14:01:34.910636+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_090051
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes from the default account created after the specified date. The command returned several IMAP protocol warnings but successfully executed, though the resulting table appears empty.

## Facts
- Command used: himalaya envelope list --account default "after 2026-09-09"
- IMAP warnings detected regarding missing text in response and unsolicited HIGHESTMODSEQ status
- The command output includes an empty table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya CLI
- envelope list
- imap_codec

_Importance: 3 · Confidence: 1_
