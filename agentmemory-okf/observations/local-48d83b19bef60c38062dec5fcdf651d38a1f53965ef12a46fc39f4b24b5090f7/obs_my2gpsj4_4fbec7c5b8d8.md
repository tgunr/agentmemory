---
type: CommandRun
title: himalaya envelope list page 2 executed via terminal
description: Listed email envelopes from default account, page 2, 60 per page
resource: agentmemory://observation/obs_my2gpsj4_4fbec7c5b8d8
tags: ["email client", "himalaya", "envelope list", "cron jobs", "commandrun"]
timestamp: 2026-12-25T04:00:19.120140+00:00
source: agentmemory
session_id: local-48d83b19bef60c38062dec5fcdf651d38a1f53965ef12a46fc39f4b24b5090f7
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list email envelopes from the default account on page 2 with page size 60. The command completed successfully in 1349 ms and returned a formatted table of email metadata including subjects, senders, dates, and sizes, though the output was truncated before completion.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 --page 2 2&>1 | head -80
- Tool: terminal, status: ok, duration: 1349 ms
- Output contained email table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Emails included cron jobs from davec@carltontc.com, USPS Informed Delivery, BackerHome, Medium Daily Digest, Readwise, etc.
- Output was truncated before completion

## Concepts
- email client
- himalaya
- envelope list
- cron jobs

## Files
- `terminal`

_Importance: 3 · Confidence: 1_
