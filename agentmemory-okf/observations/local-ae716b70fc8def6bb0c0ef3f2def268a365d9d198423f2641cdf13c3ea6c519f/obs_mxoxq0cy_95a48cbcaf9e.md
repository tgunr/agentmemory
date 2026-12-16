---
type: CommandRun
title: Inspect Himalaya config and Hermes cron jobs
description: Extracting account details and automation job configurations
resource: agentmemory://observation/obs_mxoxq0cy_95a48cbcaf9e
tags: ["cron jobs", "automation workflows", "config parsing", "Himalaya", "Hermes", "commandrun"]
timestamp: 2026-12-15T16:47:36.274723+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 4
confidence: 1
---
# Summary

The agent executed a compound command to grep configuration settings for email/display names and ran a Python script to parse Hermes cron jobs. This provides context on the user's automated notification workflows and identity settings.

## Facts
- Himalaya config (~/.config/himalaya/config.toml) contains two accounts: default (davec@mac.com) and gmail (davec@carltontc.com).
- Hermes cron jobs (/Users/davec/.hermes/cron/jobs.json) include automated tasks for 'Morning briefing', 'Important-mail monitor', and daily wind-down/start-of-day nudges.
- Automation jobs use various delivery methods including email, bot-chat, telegram, and local.

## Concepts
- cron jobs
- automation workflows
- config parsing
- Himalaya
- Hermes

## Files
- `~/.config/himalaya/config.toml`
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 4 · Confidence: 1_
