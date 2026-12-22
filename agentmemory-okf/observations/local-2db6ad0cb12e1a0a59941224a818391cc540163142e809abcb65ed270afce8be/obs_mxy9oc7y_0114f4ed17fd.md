---
type: CommandRun
title: Himalaya Gmail Deleted Messages search returned no results
description: Cron task searched Gmail Deleted Messages after 2026-12-18 with keyword filter
resource: agentmemory://observation/obs_mxy9oc7y_0114f4ed17fd
tags: ["email search", "himalaya CLI", "cron job", "commandrun"]
timestamp: 2026-12-22T05:32:09.310056+00:00
source: agentmemory
session_id: local-2db6ad0cb12e1a0a59941224a818391cc540163142e809abcb65ed270afce8be
importance: 3
confidence: 1
---
# Summary

A scheduled cron task used the himalaya CLI to search Gmail's Deleted Messages mailbox for emails after December 18, 2026, filtering for keywords related to management, deadlines, billing, support, and tickets. The search returned no matching results—only the table header was displayed—indicating no relevant emails were found in the specified criteria.

## Facts
- Tool: terminal, command used /opt/homebrew/bin/himalaya envelope search against Gmail account, mailbox "Deleted Messages"
- Search criteria: after 2026-12-18, page size 30, grep filter for from/manager/deadline/invoice/billing/support/ticket/zendesk/reply
- Output contained only table header row with no email results, followed by "--- done"
- Exit code 0, no error, duration 667ms, task ID cron:4146a8cc1cca:f1eccc623ba749e79ade218f6f62e4d2

## Concepts
- email search
- himalaya CLI
- cron job

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
