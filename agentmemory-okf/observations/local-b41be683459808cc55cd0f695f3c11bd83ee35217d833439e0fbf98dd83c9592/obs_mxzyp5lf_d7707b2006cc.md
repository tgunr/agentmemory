---
type: CommandRun
title: Inspected Hermes cron jobs for triage/inbox tasks
description: Ran a Python script in the Hermes cron directory to search jobs.json for matching prompts
resource: agentmemory://observation/obs_mxzyp5lf_d7707b2006cc
tags: ["cron jobs", "Python JSON parsing", "Hermes cron", "terminal command", "commandrun"]
timestamp: 2026-12-23T10:00:23.955403+00:00
source: agentmemory
session_id: local-b41be683459808cc55cd0f695f3c11bd83ee35217d833439e0fbf98dd83c9592
importance: 2
confidence: 1
---
# Summary

A terminal command inspected the Hermes cron job definitions for prompts containing triage or inbox. It confirmed that the Important-mail monitor job exists and runs every 30 minutes, which is relevant for understanding automated mail and triage workflows.

## Facts
- Command succeeded with exit code 0 and no error message.
- Found cron job id 4146a8cc1cca named Important-mail monitor.
- Its schedule is */30 * * * * and it is enabled.
- The search was performed in /Users/davec/.hermes/cron using jobs.json.

## Concepts
- cron jobs
- Python JSON parsing
- Hermes cron
- terminal command

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 2 · Confidence: 1_
