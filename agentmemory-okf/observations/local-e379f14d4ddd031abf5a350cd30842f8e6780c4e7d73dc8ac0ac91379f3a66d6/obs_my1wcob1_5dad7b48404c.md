---
type: CommandRun
title: Listed default mail envelopes via himalaya CLI
description: Cron task 4146a8cc1cca ran himalaya envelope list for the default account
resource: agentmemory://observation/obs_my1wcob1_5dad7b48404c
tags: ["himalaya CLI", "mail envelope listing", "cron job", "terminal", "commandrun"]
timestamp: 2026-12-24T18:30:14.797402+00:00
source: agentmemory
session_id: local-e379f14d4ddd031abf5a350cd30842f8e6780c4e7d73dc8ac0ac91379f3a66d6
importance: 3
confidence: 1
---
# Summary

A cron-triggered terminal command ran himalaya to list the default account's mail envelopes, printing a table of recent emails with metadata. This provides an inbox snapshot for triage or monitoring purposes.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60, piped through sed -n '1,70p' to display the first 70 lines.
- Output is a table of email envelopes with ID, FLAGS, SUBJECT, FROM, DATE, and SIZE columns.
- Recent emails span IDs 370164–370178, all dated 2026-12-24, including an Instagram story notification (370178), a Dental Care Oral-B iO10 VIP pick (370177), a VEVOR summer sale (370176), an Apple iCloud sign-in alert for iPhone 18 Pro (370174), a T-Mobile USA SIM change confirmation (370173), and two USAA debit alerts (370167, 370166).
- The tool output was truncated in the observation after entry 370164, so remaining rows are not visible.

## Concepts
- himalaya CLI
- mail envelope listing
- cron job
- terminal

_Importance: 3 · Confidence: 1_
