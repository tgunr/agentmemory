---
type: CommandRun
title: List Himalaya email envelopes
description: Executing himalaya envelope list command
resource: agentmemory://observation/obs_mtwrailk_a8e3253dee57
tags: ["IMAP protocol", "email envelopes", "himalaya client", "imap_codec", "commandrun"]
timestamp: 2026-09-11T09:30:55.777199+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_043017
importance: 2
confidence: 1
---
# Summary

The user queried the Himalaya email client to list recent message envelopes in JSON format. The output reveals several IMAP protocol warnings and a list of recent emails including GitHub notifications and personal newsletters.

## Facts
- Command executed: himalaya envelope list -o json --account default
- Output contains a JSON array of recent email envelopes
- IMAP warnings detected regarding missing text and unsolicited HIGHESTMODSEQ responses
- Emails include subjects related to factor/factor PRs, GitHub notifications, and newsletters

## Concepts
- IMAP protocol
- email envelopes
- himalaya client
- imap_codec

_Importance: 2 · Confidence: 1_
