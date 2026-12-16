---
type: CommandRun
title: List Himalaya email envelopes
description: Running himalaya envelope list command
resource: agentmemory://observation/obs_mtrzu735_6793ab6ab17f
tags: ["IMAP protocol", "CLI email client", "himalaya", "email envelopes", "commandrun"]
timestamp: 2026-09-08T01:31:20.027287+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_203027
importance: 2
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes using the Himalaya CLI. The output provides a snapshot of the mailbox contents and reveals some IMAP protocol warnings during the retrieval process.

## Facts
- Command used: himalaya envelope list --account default
- Output includes recent email IDs, subjects, senders, and dates
- IMAP client warnings detected regarding missing text and untagged responses
- Relevant email subjects include CI/CD failures (hermes-agent, warp)

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- email envelopes

_Importance: 2 · Confidence: 1_
