---
type: CommandRun
title: Inspect Hermes cron jobs and env configuration
description: Executing python script to filter plex-related jobs and check environment variables
resource: agentmemory://observation/obs_mxnmrb7b_173b34d0f2dd
tags: ["cron jobs", "environment variables", "Hermes cron", "commandrun"]
timestamp: 2026-12-14T18:52:55.031955+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 4
confidence: 1
---
# Summary

The agent ran a Python snippet to query the Hermes cron configuration and inspect the environment. It identified a specific Plex support script and verified that no GMAIL_APP_PW is currently set in the .env file.

## Facts
- Found one active Plex job: ID 213d0961cf10, name 'plex-support-reply-watch', script 'plex-support-watch.py'
- The cron job is enabled and has a status of 'ok'
- Checked ~/.hermes/.env for GMAIL_APP_PW; count is 0

## Concepts
- cron jobs
- environment variables
- Hermes cron

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
