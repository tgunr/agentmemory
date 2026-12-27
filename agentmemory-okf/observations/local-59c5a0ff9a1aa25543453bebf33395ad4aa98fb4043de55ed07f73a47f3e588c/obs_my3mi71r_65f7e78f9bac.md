---
type: CommandRun
title: Himalaya envelope list via terminal
description: Listed 20 recent emails from default account
resource: agentmemory://observation/obs_my3mi71r_65f7e78f9bac
tags: ["himalaya", "email envelope listing", "terminal command", "cron email notifications", "commandrun"]
timestamp: 2026-12-25T23:30:08.559058+00:00
source: agentmemory
session_id: local-59c5a0ff9a1aa25543453bebf33395ad4aa98fb4043de55ed07f73a47f3e588c
importance: 3
confidence: 1
---
# Summary

A terminal command executed himalaya to list the 20 most recent email envelopes from the default account, returning a formatted table of message headers including subjects, senders, dates, and sizes. The output shows a mix of personal correspondence, cron job notifications from syncoid-runner, and commercial emails dated 2026-12-25.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 20 2>&1 | tail -30
- Status: ok, duration 1364ms, tool_call_id: call_6d13801890bdb7d61abf813a
- Task ID: cron:4146a8cc1cca:88b997fa40454939a08e1df085c7905a
- Output table shows email IDs 370266 through 370252+ with subject, from, date, and size columns
- Messages include cron syncoid-runner notifications for datasets alpha/documentation, beta/zips, alpha/www, beta/3cl
- Other senders include Brian Roemmele Report, Facebook, DIY Road Cases Store, Kickstarter, ACME DOLL, KSGadgets, GoDaddy, Nextcloud, Canva
- Emails dated 2026-12-25 across multiple timezones

## Concepts
- himalaya
- email envelope listing
- terminal command
- cron email notifications

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
