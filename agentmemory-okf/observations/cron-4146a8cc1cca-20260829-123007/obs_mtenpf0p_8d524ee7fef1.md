---
type: CommandRun
title: List Himalaya email envelopes
description: himalaya envelope list --account default
resource: agentmemory://observation/obs_mtenpf0p_8d524ee7fef1
tags: ["CLI email client", "IMAP protocol", "himalaya", "commandrun"]
timestamp: 2026-08-29T17:30:41.348865+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_123007
importance: 2
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes using the Himalaya CLI. The output displays a table of messages and includes several IMAP protocol warnings from the client.

## Facts
- Command used: himalaya envelope list --account default --page-size 30
- Output contains a list of email IDs, flags, subjects, senders, and dates
- IMAP warnings detected regarding missing text in response and missing UNSEEN OK status
- Last email in list: ID 111628, subject "RE: New contact from DiaCom Corporation!", from Bob Doyle

## Concepts
- CLI email client
- IMAP protocol
- himalaya

_Importance: 2 · Confidence: 1_
