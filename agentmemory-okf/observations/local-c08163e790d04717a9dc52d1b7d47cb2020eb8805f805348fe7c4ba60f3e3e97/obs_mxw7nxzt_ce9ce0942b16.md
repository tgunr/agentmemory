---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Ran himalaya envelope list for default account, page size 15
resource: agentmemory://observation/obs_mxw7nxzt_ce9ce0942b16
tags: ["himalaya email CLI", "envelope listing", "mail client", "commandrun"]
timestamp: 2026-12-20T19:00:19.289582+00:00
source: agentmemory
session_id: local-c08163e790d04717a9dc52d1b7d47cb2020eb8805f805348fe7c4ba60f3e3e97
importance: 3
confidence: 1
---
# Summary

A terminal command listed the most recent 15 email envelopes from the default himalaya mail account. The command succeeded with exit code 0 and returned a table of emails sorted by date, including subjects, senders, dates, and sizes.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default --page-size 15 2&>1 | head -40
- Exit code: 0, status: ok, error_message: null
- Duration: 1350 ms
- 15 emails retrieved with IDs 369793 through 369807
- Most recent email: "😸 GPT goes freefallin'" from Product Hunt Weekly at 2026-12-20 18:22+00:00

## Concepts
- himalaya email CLI
- envelope listing
- mail client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
