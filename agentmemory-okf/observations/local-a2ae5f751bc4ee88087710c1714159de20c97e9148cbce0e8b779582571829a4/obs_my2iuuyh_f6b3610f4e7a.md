---
type: CommandRun
title: Himalaya CLI email list and message read
description: Terminal executed himalaya envelope list and message read commands
resource: agentmemory://observation/obs_my2iuuyh_f6b3610f4e7a
tags: ["Himalaya email CLI", "command line email client", "cron scheduled task", "commandrun"]
timestamp: 2026-12-25T05:00:14.777526+00:00
source: agentmemory
session_id: local-a2ae5f751bc4ee88087710c1714159de20c97e9148cbce0e8b779582571829a4
importance: 4
confidence: 1
---
# Summary

A terminal command ran the Himalaya email CLI to list envelopes from the gmail account and read a specific message from the default account. The output displayed email headers and the body of a message from Ruben regarding RE: Tomorrow. The command completed successfully in 2327ms with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 followed by himalaya message read --account default 370196
- Tool: terminal, duration 2327ms, status ok, no error
- Task ID: cron:4146a8cc1cca:b2262efc331548f8bc661c01bce68a9e
- Listed 15 gmail envelopes including multiple Re: Hermes Agent threads from davec@mac.com
- Read message 370196 from Ruben <info@foreverspin.com> to davec@mac.com, subject RE: Tomorrow, dated 2026-12-24 22:08:56 +0000

## Concepts
- Himalaya email CLI
- command line email client
- cron scheduled task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
