---
type: CommandRun
title: Hermes cron job inspection via terminal
description: Queried jobs.json and listed cron output directories
resource: agentmemory://observation/obs_my2cfgoi_07f6f26e7956
tags: ["cron job scheduling", "Hermes cron", "mail monitoring", "cron:4146a8cc1cca", "commandrun"]
timestamp: 2026-12-25T02:00:18.738697+00:00
source: agentmemory
session_id: local-6f5d5be3d45ba73b109e62c3feacb09181513b80836f885576519c212fe84d85
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Hermes cron configuration to locate mail/triage-related jobs and list recent output directories. The "Important-mail monitor" job runs every 30 minutes, is enabled, but has never run (last_run: None). Output directory listing showed recent runs from late December 2026, with the most recent output file being 2026-12-24_03-58-33.md.

## Facts
- Tool: terminal, command ran python3 to parse /Users/davec/.hermes/cron/jobs.json
- Found job id 4146a8cc1cca named "Important-mail monitor", schedule */30 * * * *, last_run None, enabled True
- Script filtered jobs containing 'inbox' or 'triage' (case-insensitive)
- Listed 10 most recent output directories under /Users/davec/.hermes/cron/output/, newest: df2ba22a5941/ dated 2026-12-24_03-58-33.md
- Command exit code 0, no error, duration 375ms

## Concepts
- cron job scheduling
- Hermes cron
- mail monitoring
- cron:4146a8cc1cca

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/cron/output/`

_Importance: 5 · Confidence: 1_
