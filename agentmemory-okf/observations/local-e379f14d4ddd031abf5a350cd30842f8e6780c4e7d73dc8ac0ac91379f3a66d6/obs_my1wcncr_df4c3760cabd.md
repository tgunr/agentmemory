---
type: CommandRun
title: Listed Gmail emails via himalaya CLI
description: Ran terminal command to enumerate email envelopes
resource: agentmemory://observation/obs_my1wcncr_df4c3760cabd
tags: ["himalaya email CLI", "Gmail envelope list", "terminal command execution", "commandrun"]
timestamp: 2026-12-24T18:30:13.563536+00:00
source: agentmemory
session_id: local-e379f14d4ddd031abf5a350cd30842f8e6780c4e7d73dc8ac0ac91379f3a66d6
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list 25 recent Gmail envelopes, successfully returning message metadata including IDs, flags, subjects, senders, dates, and sizes. The output was piped through head -40 and truncated in the observation. This is a routine email inspection operation.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2>& | head -40
- Status: ok, no error, duration 604ms
- Task ID: cron:4146a8cc1cca:35ea8ce909924efaa19252b74795a26a
- Displayed 25 email envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample subjects include: New sign-in to your Plex account, Merry Christmas! Your free seat at the 2027 Partner Summit, Re: Hermes Agent, Get Your Yard Summer-Ready
- Senders include Plex, The Termly Team, davec@mac.com, VEVOR, Trending on Nextdoor, Google AI Studio, Google Cloud Platform, Brilliant, Google Notifications, VoIP.ms
- Output was truncated after showing multiple rows

## Concepts
- himalaya email CLI
- Gmail envelope list
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
