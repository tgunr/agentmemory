---
type: CommandRun
title: List Gmail email envelopes via himalaya CLI
description: Terminal command parsing email headers with awk
resource: agentmemory://observation/obs_mxzuf0pq_b4f78a72f507
tags: ["himalaya email CLI", "envelope listing", "terminal command", "commandrun"]
timestamp: 2026-12-23T08:00:32.606472+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list Gmail email envelopes, parsing headers with awk to display flags, date, sender, and subject. The output shows a mix of personal threads and subscribed newsletters/alerts, completing successfully in 1055ms.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 100 piped through awk and head -100
- Extracted columns: FLAGS, DATE, FROM, SUBJECT
- Status: ok, duration: 1055ms
- Task ID: cron:4146a8cc1cca:1cee8bd5de8c4e3da1f43266c3c25744
- Tool call ID: call_b0b5daa3501480426bbb6283
- Output includes many "Re: Hermes Agent" emails from davec@mac.com
- Starred emails include TurnKey security alert, Ground News, Plex sign-in notifications

## Concepts
- himalaya email CLI
- envelope listing
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
