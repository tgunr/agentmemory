---
type: CommandRun
title: Himalaya email envelope listing (default and gmail accounts)
description: Cron task polled recent message IDs from two mail accounts
resource: agentmemory://observation/obs_my0k78mq_a6dfb98730d9
tags: ["email polling", "himalaya CLI", "cron scheduled task", "commandrun"]
timestamp: 2026-12-23T20:02:19.634498+00:00
source: agentmemory
session_id: local-6d50f76be3b88373212cf80d20656d9aff9321b3296fde8251908d5fc32967fa
importance: 2
confidence: 1
---
# Summary

A scheduled cron job invoked himalaya to list recent email envelopes from the default and gmail accounts, extracting message IDs via grep. Both commands succeeded with no errors, returning 23 IDs from default and 4 from gmail.

## Facts
- default account: 23 message IDs found (370076–370098)
- gmail account: 4 message IDs found (114960–114963)
- Command used himalaya envelope list with page-size 30 (default) and 5 (gmail)
- Exit code 0, no errors

## Concepts
- email polling
- himalaya CLI
- cron scheduled task

_Importance: 2 · Confidence: 1_
