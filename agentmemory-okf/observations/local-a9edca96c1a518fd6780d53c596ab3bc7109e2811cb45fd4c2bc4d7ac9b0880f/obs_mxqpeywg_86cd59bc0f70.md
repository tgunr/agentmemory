---
type: CommandRun
title: List Himalaya email envelopes
description: Running himalaya envelope list command
resource: agentmemory://observation/obs_mxqpeywg_86cd59bc0f70
tags: ["email client", "himalaya", "cron jobs", "syncoid-runner", "commandrun"]
timestamp: 2026-12-16T22:30:36.592538+00:00
source: agentmemory
session_id: local-a9edca96c1a518fd6780d53c596ab3bc7109e2811cb45fd4c2bc4d7ac9b0880f
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the most recent email envelopes using the Himalaya client. This provided a snapshot of current email activity, including system cron job notifications and personal emails.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --account default -s 25
- Output contains a list of email envelopes with ID, FLAGS, SUBJECT, FROM, DATE, and SIZE
- Includes automated cron notifications for syncoid-runner tasks on rpool/ROOT/pve-1, alpha/www, beta/3cl, and alpha/repository

## Concepts
- email client
- himalaya
- cron jobs
- syncoid-runner

## Files
- `/usr/local/bin/syncoid-runner`

_Importance: 2 · Confidence: 1_
