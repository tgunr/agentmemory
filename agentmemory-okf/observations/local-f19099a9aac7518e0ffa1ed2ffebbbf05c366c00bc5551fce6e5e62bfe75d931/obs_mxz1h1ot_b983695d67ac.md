---
type: CommandRun
title: Himalaya email envelope list via terminal
description: Listed 60 most recent email envelopes from default account
resource: agentmemory://observation/obs_mxz1h1ot_b983695d67ac
tags: ["himalaya email client", "terminal command execution", "email envelope listing", "commandrun"]
timestamp: 2026-12-22T18:30:18.317010+00:00
source: agentmemory
session_id: local-f19099a9aac7518e0ffa1ed2ffebbbf05c366c00bc5551fce6e5e62bfe75d931
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list the 60 most recent email envelopes from the default account using the himalaya CLI email client. The command succeeded in 1677ms, returning a table of recent emails with metadata such as sender, subject, timestamp, and message size, dated primarily 2026-12-22.

## Facts
- Ran command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 2&>1 | tail -60
- Command completed successfully with status ok and no error message
- Duration was 1677 ms
- Task ID: cron:4146a8cc1cca:b65c7f8a665946fb9eae827db5286cd0
- Output shows email IDs 369983 down through truncated range, with sender, subject, date, and size columns
- Sample senders include Politicrossing, Monk JCB, Amazon.com, DAV, Kickstargogo, AAA Insurance, GoDaddy Renewals

## Concepts
- himalaya email client
- terminal command execution
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
