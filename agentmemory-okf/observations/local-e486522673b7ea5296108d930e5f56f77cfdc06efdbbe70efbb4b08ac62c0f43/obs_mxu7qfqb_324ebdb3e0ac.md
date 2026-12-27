---
type: CommandRun
title: List Hermes cron jobs via Python script
description: Terminal command read jobs.json and printed job IDs and names
resource: agentmemory://observation/obs_mxu7qfqb_324ebdb3e0ac
tags: ["cron job management", "Hermes configuration", "JSON parsing", "terminal command execution", "commandrun"]
timestamp: 2026-12-19T09:26:43.235247+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 3
confidence: 1
---
# Summary

A Python one-liner was executed in the terminal to load and display all cron job IDs and names from the Hermes jobs configuration file. The command successfully listed 10 scheduled jobs covering audits, mirrors, briefings, monitors, and reminders. The command was auto-approved under a saved 'always' approval rule despite being flagged for script execution via the -c flag.

## Facts
- Executed python3 -c to load $HOME/.hermes/cron/jobs.json via terminal tool on user device
- Parsed JSON and printed id and name for each job in the list
- Listed 10 jobs including Daily Unfinished-Session Audit, agentmemory-okf-mirror, hermes-conversations-okf-mirror, nightly-okf-index, Morning briefing, Important-mail monitor, Evening wind-down, Workday start reminder, shared-skills-sync, prune-request-dumps
- Command exit code was 0 with no error; duration 466ms
- Command was flagged for script execution via -c flag and auto-approved by a saved 'always' approval
- Working directory was /Users/davec

## Concepts
- cron job management
- Hermes configuration
- JSON parsing
- terminal command execution

## Files
- `$HOME/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
