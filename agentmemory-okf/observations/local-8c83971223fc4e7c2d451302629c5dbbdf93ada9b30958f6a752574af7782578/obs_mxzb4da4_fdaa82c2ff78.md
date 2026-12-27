---
type: CommandRun
title: Listed Himalaya email envelopes and config accounts
description: Terminal command via post_tool_call hook
resource: agentmemory://observation/obs_mxzb4da4_fdaa82c2ff78
tags: ["Himalaya email client", "email envelope listing", "TOML configuration", "commandrun"]
timestamp: 2026-12-22T23:00:22.972377+00:00
source: agentmemory
session_id: local-8c83971223fc4e7c2d451302629c5dbbdf93ada9b30958f6a752574af7782578
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the Himalaya email client configuration and listed the 30 most recent envelopes from the default account. The config shows two accounts (default and gmail), and the envelope list includes cron job notifications, Amazon shipping updates, and various newsletters dated 2026-12-22.

## Facts
- Command: grep accounts/sections in ~/.config/himalaya/config.toml, then himalaya envelope list --account default -s 30
- Himalaya binary located at /opt/homebrew/bin/himalaya
- Config contains [accounts.default] at line 1 and [accounts.gmail] at line 22
- Listed 30 recent email envelopes from default account, IDs 369992-370007
- Emails include cron syncoid-runner alerts, Amazon shipping notices, newsletters, and political updates
- Task ID: cron:4146a8cc1cca:ec49f56f761c4144bc36cbec6f75f0d0; status ok; duration 1366ms

## Concepts
- Himalaya email client
- email envelope listing
- TOML configuration

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
