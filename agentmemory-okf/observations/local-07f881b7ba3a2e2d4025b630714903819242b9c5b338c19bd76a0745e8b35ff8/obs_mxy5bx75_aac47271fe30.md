---
type: CommandRun
title: himalaya envelope search for unseen emails returned empty
description: post_tool_call hook, terminal command
resource: agentmemory://observation/obs_mxy5bx75_aac47271fe30
tags: ["email envelope search", "himalaya CLI", "unseen messages", "commandrun"]
timestamp: 2026-12-22T03:30:31.505795+00:00
source: agentmemory
session_id: local-07f881b7ba3a2e2d4025b630714903819242b9c5b338c19bd76a0745e8b35ff8
importance: 2
confidence: 1
---
# Summary

A terminal command searched the default himalaya email account for unseen (not flag seen) envelopes. It completed successfully in 1.49 seconds but returned zero matching messages, shown as an empty table with only column headers.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope search --account default --page-size 40 'not flag seen' 2&>1 | tail -45
- Exit code 0, no error, status ok, duration 1490 ms
- Result table empty: headers ID, FLAGS, SUBJECT, FROM, DATE, SIZE with no rows
- Task ID: cron:4146a8cc1cca:970e2eb3c8124fb287f017a670040525

## Concepts
- email envelope search
- himalaya CLI
- unseen messages

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
