---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Ran himalaya envelope list with page-size 30 on default account
resource: agentmemory://observation/obs_mxzuejz9_e3e582ed3457
tags: ["himalaya CLI", "IMAP envelope listing", "メールクライアント", "commandrun"]
timestamp: 2026-12-23T08:00:10.917699+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 2
confidence: 1
---
# Summary

A terminal command listed email envelope headers using the himalaya CLI for the default account, returning 30 messages with metadata including ID, flags, subject, sender, date, and size. The command completed successfully in 1170 ms with no errors, providing a snapshot of recent inbox activity across personal, cron, security, and commercial sources.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 30
- Tool: terminal, task_id: cron:4146a8cc1cca:1cee8bd5de8c4e3da1f43266c3c25744, tool_call_id: call_ff7f0d31b8de8c75d40a1d48
- Duration: 1170 ms, status: ok, no error
- Output truncated but shows email IDs 370022 down to at least 370006
- Emails span dates 2026-12-22 to 2026-12-23 with senders including Fidelity, Polymaker, root, Harbor Freight, Smithery Security Team, Klarna, The 713 Evening, Trending on Nextdoor

## Concepts
- himalaya CLI
- IMAP envelope listing
- メールクライアント

_Importance: 2 · Confidence: 1_
