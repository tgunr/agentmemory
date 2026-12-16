---
type: CommandRun
title: Inspect morning briefing cron job and himalaya config
description: Checking cron job details and tool availability
resource: agentmemory://observation/obs_mxovyyxr_00766fc7ca73
tags: ["cron schedule", "morning briefing", "google-workspace skill", "himalaya config", "commandrun"]
timestamp: 2026-12-15T15:58:35.103660+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 4
confidence: 1
---
# Summary

The user ran a command to parse the cron jobs JSON file and specifically extract details for the 'Morning briefing' job. The output revealed the scheduling, the specific prompt instructions (including reliance on google-workspace documentation), and verified the existence of the himalaya configuration and binary.

## Facts
- Job name: "Morning briefing"
- Schedule: cron "0 8 * * *" (8:00 AM)
- Job prompt requires following google-workspace skill's references/daily-brief.md procedure
- himalaya config located at ~/.config/himalaya/config.toml
- himalaya binary is located at /opt/homebrew/bin/himalaya

## Concepts
- cron schedule
- morning briefing
- google-workspace skill
- himalaya config

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
