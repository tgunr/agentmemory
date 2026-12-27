---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Ran date + himalaya envelope list --account default --page-size 20
resource: agentmemory://observation/obs_mxvusu63_dd8b11c413c2
tags: ["himalaya email CLI", "envelope list", "terminal command", "commandrun"]
timestamp: 2026-12-20T13:00:12.601125+00:00
source: agentmemory
session_id: local-5885d6c4c156375d12905f09440756c8fa3cab2cc0e6d973a35cb55368b0f168
importance: 2
confidence: 1
---
# Summary

A terminal command listed the current date and the 20 most recent email envelopes from the default himalaya account. The output shows recent messages from newsletters, Kickstarter updates, Amazon shipping notices, and Proxmox cron job reports, confirming himalaya is functional for envelope listing.

## Facts
- Command executed: date; echo "---"; /opt/homebrew/bin/himalaya envelope list --account default --page-size 20 2&>1 | tail -30
- System date shown: Sun Dec 20 07:00:11 CST 2026
- Email list returned 20 envelopes with IDs 369768 through 369783
- Sample senders include Kickstarter Pledges, Tangle, Medium Daily Digest, Amazon.com, and cron jobs from davec@carltontc.com

## Concepts
- himalaya email CLI
- envelope list
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
