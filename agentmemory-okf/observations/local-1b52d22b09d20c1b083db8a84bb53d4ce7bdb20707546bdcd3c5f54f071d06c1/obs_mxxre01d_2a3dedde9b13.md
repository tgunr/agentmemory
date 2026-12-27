---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: terminal command listing 25 recent emails from gmail account
resource: agentmemory://observation/obs_mxxre01d_2a3dedde9b13
tags: ["himalaya CLI", "email envelope listing", "Gmail", "terminal command", "commandrun"]
timestamp: 2026-12-21T21:00:13.873929+00:00
source: agentmemory
session_id: local-1b52d22b09d20c1b083db8a84bb53d4ce7bdb20707546bdcd3c5f54f071d06c1
importance: 3
confidence: 1
---
# Summary

The terminal ran himalaya to list Gmail email envelopes, retrieving 25 recent messages in a formatted table. The output shows email metadata including subjects from Starlink, Hermes Agent threads, Google services, Nextdoor, and Link, all dated 2026-12-21.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2&>1 | tail -40
- Tool: terminal, status: ok, duration: 881ms, task_id: cron:4146a8cc1cca:3ef5e8829ec443608eca230626f8ff30
- Output is a table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Visible emails include Starlink promotion, multiple Hermes Agent replies from davec@mac.com, Google AI Studio, Nextdoor, Link, and Google Payments
- Email IDs range from 114848 to 114862, dated 2026-12-21, with some flagged by *

## Concepts
- himalaya CLI
- email envelope listing
- Gmail
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
