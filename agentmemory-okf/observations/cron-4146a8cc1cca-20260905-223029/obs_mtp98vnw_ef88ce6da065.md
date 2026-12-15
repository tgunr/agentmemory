---
type: CommandRun
title: List IMAP inbox messages
description: Using himalaya CLI to fetch email envelopes
resource: agentmemory://observation/obs_mtp98vnw_ef88ce6da065
tags: ["IMAP", "CLI email client", "envelope list", "commandrun"]
timestamp: 2026-09-06T03:31:23.074600+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_223029
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list the contents of their default IMAP INBOX using the himalaya tool. The output displays a table of email subjects, senders, and dates, alongside some IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default --folder INBOX
- Found 10 recent messages in the inbox ranging from ID 112053 to 112075
- Includes warnings from imap_codec and imap_client regarding missing text and untagged responses
- HIGHESTMODSEQ is 15404988

## Concepts
- IMAP
- CLI email client
- envelope list

_Importance: 2 · Confidence: 1_
