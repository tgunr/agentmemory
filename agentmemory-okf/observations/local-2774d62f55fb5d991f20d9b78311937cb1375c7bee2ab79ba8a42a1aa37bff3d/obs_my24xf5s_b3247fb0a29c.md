---
type: CommandRun
title: himalaya envelope list retrieved 40 recent emails
description: Terminal command listing email headers from default account
resource: agentmemory://observation/obs_my24xf5s_b3247fb0a29c
tags: ["himalaya email CLI", "envelope list", "cron email monitoring", "commandrun"]
timestamp: 2026-12-24T22:30:19.648171+00:00
source: agentmemory
session_id: local-2774d62f55fb5d991f20d9b78311937cb1375c7bee2ab79ba8a42a1aa37bff3d
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list the 40 most recent email envelopes from the default account, filtering output to show index, subject, sender, and date. The inbox contains a mix of commercial, security, and system emails, including cron job notifications about syncoid dataset backups. This was a routine inbox inspection with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -s 40, piped through sed and awk to extract columns 1,3,4,5
- Duration: 1164 ms, status ok, no error
- Output shows 40 email envelopes dated 2026-12-24 from senders including Apple, Uber, Etsy, PayPal, Robinhood, Instagram, Etsy, Tractor Supply Company, USAA, and others
- Two cron emails from root@pve regarding syncoid-runner for datasets alpha/www and beta/3cl at 15:00-06:00
- Output was truncated after message 370174

## Concepts
- himalaya email CLI
- envelope list
- cron email monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
