---
type: CommandRun
title: List emails using himalaya CLI
description: Ran terminal command to enumerate recent emails from default account
resource: agentmemory://observation/obs_my1wclgj_69f8f3960d40
tags: ["himalaya CLI", "email envelope list", "terminal command", "commandrun"]
timestamp: 2026-12-24T18:30:11.107696+00:00
source: agentmemory
session_id: local-e379f14d4ddd031abf5a350cd30842f8e6780c4e7d73dc8ac0ac91379f3a66d6
importance: 2
confidence: 1
---
# Summary

The agent executed a himalaya CLI command to list the most recent 25 emails from the default mail account. The command completed successfully and returned a formatted table of message headers, useful for reviewing inbox activity without opening a mail client.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 2>&1 | head -60
- Tool: terminal, task ID cron:4146a8cc1cca:35ea8ce909924efaa19252b74795a26a
- Status: ok, duration 1165 ms, no error
- Output is a table of 25 emails with ID, flags, subject, from, date, and size columns
- Senders include Instagram, Apple, T-Mobile, USAA, VEVOR, MoreBeer!, and others

## Concepts
- himalaya CLI
- email envelope list
- terminal command

_Importance: 2 · Confidence: 1_
