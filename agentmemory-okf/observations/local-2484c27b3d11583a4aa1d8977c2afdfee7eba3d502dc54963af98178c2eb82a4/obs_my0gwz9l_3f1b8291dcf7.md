---
type: CommandRun
title: List Gmail envelopes via himalaya (cron job)
description: Cron-triggered email check pulling 60 most recent envelopes from gmail account
resource: agentmemory://observation/obs_my0gwz9l_3f1b8291dcf7
tags: ["himalaya CLI", "email automation", "cron job", "Gmail envelope listing", "commandrun"]
timestamp: 2026-12-23T18:30:22.089830+00:00
source: agentmemory
session_id: local-2484c27b3d11583a4aa1d8977c2afdfee7eba3d502dc54963af98178c2eb82a4
importance: 2
confidence: 1
---
# Summary

A cron-scheduled himalaya command listed the 60 most recent Gmail envelopes. The mailbox shows an active thread "Re: Hermes Agent" with davec@mac.com, a VoIP.ms low-balance alert, and various newsletter/marketing emails. No errors occurred.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60, parsed with awk on '┆' delimiter
- Output is a table of FROM | SUBJECT | DATE for recent emails
- Multiple "Re: Hermes Agent" emails from davec@mac.com throughout 2026-12-23
- VoIP.ms low balance alert received 2026-12-23 09:39-05:00
- Other senders: Atomm, Makera, Quora Digest, Internxt
- Task ID prefix cron:4146a8cc1cca, indicating scheduled execution

## Concepts
- himalaya CLI
- email automation
- cron job
- Gmail envelope listing

_Importance: 2 · Confidence: 1_
