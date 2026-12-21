---
type: CommandRun
title: List Hermes cron directory and grep for inbox references
description: Terminal command executed successfully
resource: agentmemory://observation/obs_mxwou27e_e04f360bee6b
tags: ["cron jobs", "Hermes automation", "email inbox triage", "job scheduling", "commandrun"]
timestamp: 2026-12-21T03:00:58.154506+00:00
source: agentmemory
session_id: local-1a20cfdb508ff7927aa463f3fde0293f588429596d616dff3d0589b2a4d946ea
importance: 3
confidence: 1
---
# Summary

The agent inspected the Hermes cron directory to locate job definitions referencing "inbox". The listing revealed email triage related files including email-inbox-triage and state files, and grep confirmed jobs.json contains "inbox" references. This indicates email inbox triage is configured as a scheduled cron job.

## Facts
- Command: ls ~/.hermes/cron/ 2>/dev/null; grep -rl "inbox" ~/.hermes/cron/*.json 2>/dev/null | head
- Directory contents include email-inbox-triage, email-triage-state.json, email-triage-lastrun, inbox_triage_lastrun, jobs.json, and various jobs.json backups
- grep found "inbox" in /Users/davec/.hermes/cron/jobs.json
- Exit code 0, no errors, duration 127ms
- Task ID: cron:4146a8cc1cca:00e58c0b058445b7ac32e853530e476e

## Concepts
- cron jobs
- Hermes automation
- email inbox triage
- job scheduling

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `~/.hermes/cron/`

_Importance: 3 · Confidence: 1_
