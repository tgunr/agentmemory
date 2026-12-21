---
type: CommandRun
title: himalaya email envelope search for gmail on 2026-12-20
description: Terminal command listing email headers from December 20, 2026
resource: agentmemory://observation/obs_mxwpvv9o_4b61e541fcd6
tags: ["himalaya CLI", "email envelope search", "gmail integration", "commandrun"]
timestamp: 2026-12-21T03:30:22.092024+00:00
source: agentmemory
session_id: local-78e5e04e6b967e4707fe13bf413b6fe54cba7cd0d1a588c2c8cdf7c2d4f80e5d
importance: 4
confidence: 1
---
# Summary

A terminal command executed himalaya to search email envelopes in the gmail account for December 20, 2026. The command completed successfully in 1131 ms and returned a table of email headers, dominated by "Re: Hermes Agent" threads from davec@mac.com alongside newsletters and receipts.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail date 2026-12-20 2&>1 | tail -40
- Account: gmail; date filter: 2026-12-20; status: ok, no error; duration: 1131 ms
- Task ID: cron:4146a8cc1cca:6ad98ac0abee47f1b82fef8ac9aa9fcf; tool_call_id: call_f908d5615f664a7f1a863123
- Results include multiple "Re: Hermes Agent" emails from davec@mac.com, plus messages from Nextdoor Local News, Quora Digest, MyMiniFactory, and Kilo Code

## Concepts
- himalaya CLI
- email envelope search
- gmail integration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
