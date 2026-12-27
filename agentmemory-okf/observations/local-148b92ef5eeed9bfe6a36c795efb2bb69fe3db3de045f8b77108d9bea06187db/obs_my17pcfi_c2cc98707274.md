---
type: CommandRun
title: List recent email envelopes via himalaya
description: Terminal command to enumerate the default account's latest mail
resource: agentmemory://observation/obs_my17pcfi_c2cc98707274
tags: ["Himalaya mail client", "email envelope listing", "terminal CLI", "cron job monitoring", "Sanoid/Syncoid ZFS snapshots", "commandrun"]
timestamp: 2026-12-24T07:00:15.534442+00:00
source: agentmemory
session_id: local-148b92ef5eeed9bfe6a36c795efb2bb69fe3db3de045f8b77108d9bea06187db
importance: 2
confidence: 1
---
# Summary

Ran a Himalaya mail command to list the 25 most recent envelopes for the default account. The results show a mix of system monitoring alerts from root, recurring syncoid cleanup cron reports, and various marketing/news messages. This provides an overview of recent mail activity, including notable critical/warning monitoring notices worth reviewing.

## Facts
- Command run: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 (piped through tail -30); status ok, duration 1521 ms, no error.
- Output is a formatted table of up to 25 recent email envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE.
- Top entries include "Sanoid/Syncoid Monitoring: Warnings" (ID 370126) and "Sanoid/Syncoid Monitoring: Critical Issues" (ID 370125), both from root dated 2026-12-24 00:00-06:00.
- Cron emails from davec@carltontc.com report /usr/local/bin/syncoid-runner --cleanup runs for datasets rpool/ROOT/pve-1, dpool, alpha/documentation, and beta/zips (IDs 370123, 370122, 370114, 370113).
- Other mail includes marketing/news items from Affinity (370124), ACME DOLL (370121), Beamer for Mac and Softorino (370120/370119), Houston Chronicle (370118), Robinhood (370117), USAA (370116), Cornell Lab (370115), Onefinity CNC Forum (370112), and TSC Store Card (370111).

## Concepts
- Himalaya mail client
- email envelope listing
- terminal CLI
- cron job monitoring
- Sanoid/Syncoid ZFS snapshots

_Importance: 2 · Confidence: 1_
