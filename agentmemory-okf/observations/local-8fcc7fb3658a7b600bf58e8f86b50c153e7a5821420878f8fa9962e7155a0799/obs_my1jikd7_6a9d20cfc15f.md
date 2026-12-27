---
type: CommandRun
title: Gmail envelope sender frequency analysis via himalaya
description: Cron task enumerated top email senders from Gmail account
resource: agentmemory://observation/obs_my1jikd7_6a9d20cfc15f
tags: ["himalaya email client", "shell pipeline", "email sender frequency analysis", "cron task", "commandrun"]
timestamp: 2026-12-24T12:30:54.619470+00:00
source: agentmemory
session_id: local-8fcc7fb3658a7b600bf58e8f86b50c153e7a5821420878f8fa9962e7155a0799
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya email client to list Gmail envelopes, then piped the output through awk, sort, and uniq to count message frequency by sender address. The analysis shows davec@mac.com as the most frequent sender with 44 messages, followed by Quora Digest with 8. The command completed successfully with exit code 0.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -s 80 | awk -F'┆' 'NF>4{gsub(/^ +| +$/,"",$4); print $4}' | sort | uniq -c | sort -rn
- Top sender: davec@mac.com with 44 messages
- Second sender: Quora Digest with 8 messages
- Other notable senders: Quora Suggested Spaces (3), Plex (3), MyMiniFactory (3), Ground News (3)
- Exit code: 0, no error, duration 1622ms
- Task ID: cron:4146a8cc1cca:9d089db1c53e458fa903b84404e38124

## Concepts
- himalaya email client
- shell pipeline
- email sender frequency analysis
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
