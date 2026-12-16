---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email messages via himalaya CLI
resource: agentmemory://observation/obs_mtsl8ox6_6f60d9ac1ee0
tags: ["IMAP protocol", "CLI email client", "himalaya envelope list", "commandrun"]
timestamp: 2026-09-08T11:30:28.260986+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_063003
importance: 3
confidence: 1
---
# Summary

The user listed the most recent email envelopes using the Himalaya CLI. The output shows a table of email metadata and several IMAP-related warnings during the retrieval process.

## Facts
- Command executed: himalaya envelope list --account default
- Found multiple emails including notifications from 'tgunr/hermes-agent' and 'tgunr/warp'
- IMAP warnings observed: missing text in response and unsolicited HIGHESTMODSEQ status
- Email IDs range from 112099 to 112112 in the visible sample

## Concepts
- IMAP protocol
- CLI email client
- himalaya envelope list

_Importance: 3 · Confidence: 1_
