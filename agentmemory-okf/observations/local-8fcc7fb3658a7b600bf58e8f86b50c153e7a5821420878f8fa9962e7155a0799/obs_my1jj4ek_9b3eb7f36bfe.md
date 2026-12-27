---
type: CommandRun
title: Listed Junk folder emails via himalaya CLI
description: Ran terminal command to view recent junk envelopes on two email accounts
resource: agentmemory://observation/obs_my1jj4ek_9b3eb7f36bfe
tags: ["himalaya CLI", "email envelope listing", "Junk folder management", "メールクライアント", "commandrun"]
timestamp: 2026-12-24T12:31:20.588393+00:00
source: agentmemory
session_id: local-8fcc7fb3658a7b600bf58e8f86b50c153e7a5821420878f8fa9962e7155a0799
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list the 15 most recent envelopes from the Junk folder on both the default and gmail accounts. The default account had 15 junk messages spanning early morning to late morning on 2026-12-24, while the Gmail Junk folder was empty. The command completed successfully with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -m Junk -s 15 and --account gmail -m Junk -s 15
- Default account Junk folder contained 15 emails, most recent IDs 267801 (2026-12-24 11:50+00:00) down to 267787 (2026-12-24 03:11+00:00)
- Gmail Junk folder was empty
- Execution status: ok, exit_code: 0, duration: 1281ms
- Task ID: cron:4146a8cc1cca:9d089db1c53e458fa903b84404e38124

## Concepts
- himalaya CLI
- email envelope listing
- Junk folder management
- メールクライアント

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
