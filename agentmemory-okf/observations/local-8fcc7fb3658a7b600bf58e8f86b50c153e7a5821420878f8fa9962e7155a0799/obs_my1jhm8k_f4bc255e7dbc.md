---
type: CommandRun
title: Listed Gmail email envelopes via himalaya CLI
description: Ran himalaya envelope list --account gmail -s 25
resource: agentmemory://observation/obs_my1jhm8k_f4bc255e7dbc
tags: ["himalaya email client", "IMAP envelope listing", "Gmail account", "terminal command execution", "commandrun"]
timestamp: 2026-12-24T12:30:10.388343+00:00
source: agentmemory
session_id: local-8fcc7fb3658a7b600bf58e8f86b50c153e7a5821420878f8fa9962e7155a0799
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list the 25 most recent email envelopes from a Gmail account using the himalaya CLI email client. The command completed successfully in 813 ms, returning a formatted table of message headers including subjects, senders, dates, and sizes. The output was truncated mid-list, showing a mix of personal correspondence (Re: Hermes Agent) and mailing list digests.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -s 2&gt;1
- Tool: terminal, duration 813 ms, status ok, no error
- Task ID: cron:4146a8cc1cca:9d089db1c53e458fa903b84404e38124
- Output is a table of 25 email envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Visible senders include davec@mac.com (Re: Hermes Agent threads), Quora Digest, Plex, MyMiniFactory, and Grok Bot
- Message sizes in the visible rows range from approximately 8.73 KiB to 106.37 KiB
- Output was truncated after the 13th row (ID 114973)

## Concepts
- himalaya email client
- IMAP envelope listing
- Gmail account
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
