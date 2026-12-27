---
type: CommandRun
title: List email envelopes from Junk and Gmail Spam folders
description: Terminal command via himalaya CLI, task cron:4146a8cc1cca
resource: agentmemory://observation/obs_mxzda3fl_4508a3e61571
tags: ["himalaya CLI email client", "email envelope listing", "spam/junk folder monitoring", "cron scheduled task", "commandrun"]
timestamp: 2026-12-23T00:00:49.377801+00:00
source: agentmemory
session_id: local-acd04289c7d3964d41c2c2688ac94a44c7f3a0fffe1fdb2a108482d456f861a2
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list the 12 most recent envelopes from the default account's Junk folder and Gmail's [Gmail]/Spam folder. The Junk folder output displayed message metadata including Japanese and English spam subjects; the Gmail Spam output was truncated after its section header. This appears to be a scheduled cron task monitoring spam folders.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account default -m Junk -s 12 and --account gmail -m "[Gmail]/Spam" -s 12
- Status: ok, duration: 1935ms, no error
- Default/Junk folder returned 12 envelopes (IDs 267712-267723) with subjects, senders, dates, sizes
- Sample spam subjects include truck shifting issue, testosterone boost, gold coins, Japanese subject "お手続き期限のご案内" from SAISON カスタムサポート
- Gmail Spam section header printed but output was truncated in observation
- Task ID: cron:4146a8cc1cca:7a42f5fc7fa94055958393383664db57

## Concepts
- himalaya CLI email client
- email envelope listing
- spam/junk folder monitoring
- cron scheduled task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
