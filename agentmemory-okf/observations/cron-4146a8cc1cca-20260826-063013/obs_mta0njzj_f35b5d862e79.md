---
type: file_write
title: Create headless IMAP triage script
description: Automated email classification for important-mail monitoring
resource: agentmemory://observation/obs_mta0njzj_f35b5d862e79
tags: ["IMAP triage", "regex heuristics", "email classification", "headless automation", "file_write"]
timestamp: 2026-08-26T11:34:18.605136+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_063013
importance: 6
confidence: 1
---
# Summary

A Python script was created to automate the triage of incoming Gmail messages. It uses regex-based heuristics to separate bulk/noise from time-sensitive requests, facilitating an "Important-mail" monitor cron job.

## Facts
- Script uses imaplib to connect to imap.gmail.com
- Implements regex-based heuristics for noise/bulk detection (NOISE_SENDERS, LIST_INDICATORS)
- Implements urgency detection using DEADLINE and REQUEST regex patterns
- Filters messages based on INTERNALDATE vs last successful run
- Outputs JSON results containing classified candidate messages

## Concepts
- IMAP triage
- regex heuristics
- email classification
- headless automation

## Files
- `/private/tmp/hermes-mail-triage.py`

_Importance: 6 · Confidence: 1_
