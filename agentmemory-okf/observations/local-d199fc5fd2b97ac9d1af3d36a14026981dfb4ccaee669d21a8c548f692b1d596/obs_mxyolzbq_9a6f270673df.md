---
type: CommandRun
title: List recent emails via himalaya
description: Retrieved 30 most recent inbox envelopes for default account
resource: agentmemory://observation/obs_mxyolzbq_9a6f270673df
tags: ["email listing", "himalaya CLI", "commandrun"]
timestamp: 2026-12-22T12:30:13.526345+00:00
source: agentmemory
session_id: local-d199fc5fd2b97ac9d1af3d36a14026981dfb4ccaee669d21a8c548f692b1d596
importance: 2
confidence: 1
---
# Summary

Ran himalaya to list the 30 most recent emails in the default account. The inbox contains a mix of newsletters, transactional mail, and cron job notifications from 2026-12-22. No errors occurred.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 30
- Returned 30 envelopes with IDs 369943 down to at least 369930 (output truncated)
- All emails dated 2026-12-22
- Senders include Medium Daily Digest, Houston Chronicle, Readwise, Willis Patch, D-Wave, USAA, TikTok Shop, davec@carltontc.com (cron syncoid-runner), Chase, and others
- Email sizes range from ~9.67 KiB to ~103.40 KiB

## Concepts
- email listing
- himalaya CLI

_Importance: 2 · Confidence: 1_
