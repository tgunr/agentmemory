---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email client for recent messages
resource: agentmemory://observation/obs_mtv6hx1i_f0d7ec95f38b
tags: ["IMAP protocol", "CLI email client", "himalaya", "commandrun"]
timestamp: 2026-09-10T07:01:02.976239+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_020035
importance: 2
confidence: 1
---
# Summary

The user listed the recent email envelopes using the Himalaya CLI. The output shows several recent emails and includes some IMAP protocol warnings from the client.

## Facts
- Command executed: himalaya envelope list --account default
- Output contains IMAP warnings regarding missing text and unsolicited responses
- Recent email subject: "[tgunr/hermes-agent] Run failed: Install & Update E2E - main (8630981)"
- HIGHESTMODSEQ is 15421002

## Concepts
- IMAP protocol
- CLI email client
- himalaya

_Importance: 2 · Confidence: 1_
