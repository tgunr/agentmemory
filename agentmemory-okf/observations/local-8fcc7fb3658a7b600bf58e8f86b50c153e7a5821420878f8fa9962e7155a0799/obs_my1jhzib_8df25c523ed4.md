---
type: CommandRun
title: Listed and counted email sender frequencies via himalaya CLI
description: Ran terminal command to extract top envelope senders from default account
resource: agentmemory://observation/obs_my1jhzib_8df25c523ed4
tags: ["himalaya email CLI", "shell pipeline text processing", "email sender frequency analysis", "commandrun"]
timestamp: 2026-12-24T12:30:27.587864+00:00
source: agentmemory
session_id: local-8fcc7fb3658a7b600bf58e8f86b50c153e7a5821420878f8fa9962e7155a0799
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list recent email envelopes from the himalaya email client (default account, 80 messages), extract sender names via awk field parsing, and rank them by frequency. The output shows davec@carltontc.com as the most frequent sender with 13 emails, followed by support@filefinity.com with 5. The command completed successfully with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -s 80 piped through awk to extract field 4, then sort | uniq -c | sort -rn
- Task ID: cron:4146a8cc1cca:9d089db1c53e458fa903b84404e38124
- Top sender: davec@carltontc.com with 13 messages
- Second: support@filefinity.com with 5 messages
- Command exit code: 0, no error, duration 1427ms

## Concepts
- himalaya email CLI
- shell pipeline text processing
- email sender frequency analysis

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
