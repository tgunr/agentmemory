---
type: CommandRun
title: Search cron jobs for mail-related tasks
description: Executing Python script to filter jobs.json
resource: agentmemory://observation/obs_mxnmd1wa_c4632e6cdffa
tags: ["cron jobs", "automation", "hermes cron", "commandrun"]
timestamp: 2026-12-14T18:41:49.786577+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 3
confidence: 1
---
# Summary

The user executed a Python script to parse the Hermes cron configuration. The script filtered for jobs containing 'mail' or 'himalaya' in their prompt, name, or script fields to identify email-related automation.

## Facts
- Target file: /Users/davec/.hermes/cron/jobs.json
- Identified job 'a9b330e497a5' (Morning briefing) delivers via email and bot-chat
- Identified job '4146a8cc1cca' (Important-mail monitor) delivers via local, email, and bot-chat

## Concepts
- cron jobs
- automation
- hermes cron

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
