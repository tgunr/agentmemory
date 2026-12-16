---
type: CommandRun
title: List email envelopes via Himalaya CLI
description: Querying email messages for 2026-09-08
resource: agentmemory://observation/obs_mtsl9ghe_d029ab7dc7dd
tags: ["himalaya cli", "imap protocol", "email envelope", "commandrun"]
timestamp: 2026-09-08T11:31:03.982025+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_063003
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes for the current date using the Himalaya CLI. The output displays a table of recent messages, including support emails and newsletters, despite some IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-08
- IMAP warnings encountered regarding missing text and untagged responses
- Message ID 112112: Re: [#ANKER-TNU2869281383]: Screenshot from anker support team
- Message ID 112111: Quora Digest email (marked as seen)
- Message ID 112110: Quora Suggested Spaces email (marked as seen)

## Concepts
- himalaya cli
- imap protocol
- email envelope

_Importance: 2 · Confidence: 1_
