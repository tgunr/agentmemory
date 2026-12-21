---
type: CommandRun
title: Listed Hermes cron jobs matching 'inbox' prompt
description: Ran python3 filter against ~/.hermes/cron/jobs.json via terminal
resource: agentmemory://observation/obs_mxwbyg8w_fbbc48e995c1
tags: ["cron job scheduling", "hermes cron system", "JSON configuration filtering", "commandrun"]
timestamp: 2026-12-20T21:00:27.968108+00:00
source: agentmemory
session_id: local-b2467e248e78f94954ba383770de442808d63a26a7f1b6a91375354b7533feee
importance: 5
confidence: 1
---
# Summary

A python3 one-liner read jobs.json from the Hermes cron directory and printed jobs whose prompt contains 'inbox'. It returned a single enabled cron job, 'Important-mail monitor', running every 30 minutes, confirming an existing scheduled task configuration.

## Facts
- Tool: terminal; command filtered jobs.json for prompts containing 'inbox'
- Task ID: cron:4146a8cc1cca:69fa1393cb5c4d878e04e2ec2c3fddf9
- Found job id 4146a8cc1cca named 'Important-mail monitor', schedule {'kind': 'cron', 'expr': '*/30 * * * *', 'display': '*/30 * * * *'}, enabled True
- Command exited 0 with no error; cwd was /Users/davec/.hermes/cron
- Jobs file path: ~/.hermes/cron/jobs.json

## Concepts
- cron job scheduling
- hermes cron system
- JSON configuration filtering

## Files
- `~/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
