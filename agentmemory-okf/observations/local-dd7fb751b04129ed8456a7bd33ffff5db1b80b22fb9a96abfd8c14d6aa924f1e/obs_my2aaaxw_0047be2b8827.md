---
type: CommandRun
title: Himalaya email search via terminal command
description: Searched email envelopes after 2026-12-23 using himalaya CLI
resource: agentmemory://observation/obs_my2aaaxw_0047be2b8827
tags: ["email search", "himalaya CLI", "terminal command", "cron task", "commandrun"]
timestamp: 2026-12-25T01:00:18.788671+00:00
source: agentmemory
session_id: local-dd7fb751b04129ed8456a7bd33ffff5db1b80b22fb9a96abfd8c14d6aa924f1e
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search email envelopes in the default account for messages after 2026-12-23, limited to 60 results and truncated to 70 lines. The command completed successfully in 1358 ms and returned a formatted table of recent emails from various senders including Robinhood, PayPal, USAA, and Apple.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --page-size 60 "after 2026-12-23" 2>&1 | head -70
- Duration: 1358 ms
- Status: ok, no error
- Returned formatted envelope table with ID, flags, subject, from, date, and size columns
- Sample senders include Robinhood, service@paypal.com, USAA, Nextdoor, Uber, Apple, Polymaker, Kickstarter Pledges
- Task ID: cron:4146a8cc1cca:7c293c8a65fe4c389aaca2fcf63c5339
- Tool call ID: call_dd23dcd519d03772697a7cbc

## Concepts
- email search
- himalaya CLI
- terminal command
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
