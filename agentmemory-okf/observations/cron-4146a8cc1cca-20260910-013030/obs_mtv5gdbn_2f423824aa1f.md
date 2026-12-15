---
type: CommandRun
title: List mailboxes and search emails via himalaya
description: Attempting to list envelopes in INBOX and list all mailboxes
resource: agentmemory://observation/obs_mtv5gdbn_2f423824aa1f
tags: ["CLI search syntax", "email mailbox structure", "himalaya CLI", "commandrun"]
timestamp: 2026-09-10T06:31:51.134184+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_013030
importance: 3
confidence: 1
---
# Summary

The user attempted to list recent emails in the INBOX using a search query that the himalaya CLI does not support. The command successfully listed available mailboxes, showing a structure containing Airmail and Gmail accounts.

## Facts
- The command `himalaya envelope list --account default -s 20 folder INBOX` failed due to a syntax error.
- Himalaya error: `folder INBOX` is not a valid search query; expected `from` or `flag`.
- Available mailboxes include Playnet, Receipts, Sent Messages, Serials, Unroll.me, Unsubscribe, Woodworking, and several [Airmail] and [Gmail] subfolders.

## Concepts
- CLI search syntax
- email mailbox structure
- himalaya CLI

_Importance: 3 · Confidence: 1_
