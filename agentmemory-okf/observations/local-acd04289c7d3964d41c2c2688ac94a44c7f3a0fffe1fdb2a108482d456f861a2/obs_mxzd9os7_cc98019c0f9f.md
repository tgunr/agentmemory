---
type: CommandRun
title: Inspected Hermes cron directory and searched for urgency references
description: Terminal command listing ~/.hermes/cron/ and grepping for "urgency" across cron, skills, and shared-skills
resource: agentmemory://observation/obs_mxzd9os7_cc98019c0f9f
tags: ["cron job management", "urgency search", "hermes cron system", "commandrun"]
timestamp: 2026-12-23T00:00:30.391276+00:00
source: agentmemory
session_id: local-acd04289c7d3964d41c2c2688ac94a44c7f3a0fffe1fdb2a108482d456f861a2
importance: 4
confidence: 1
---
# Summary

A terminal command listed the Hermes cron directory contents and searched for files containing "urgency". The search found matches in several jobs.json backup files and daily output markdown files under task 4146a8cc1cca dated December 21-22, 2026, indicating urgency-related cron job configuration and execution history exist in those locations.

## Facts
- Command: ls ~/.hermes/cron/ | head -40; echo ---; grep -ril "urgency" ~/.hermes/cron ~/.hermes/skills ~/.hermes/shared-skills 2>/dev/null | head -20
- Command completed successfully with exit_code 0 and no error (duration_ms: 817)
- Cron directory contains: admissions, catch_up_occurrences, deliveries.db, dispatch_held.json, email-inbox-triage, executions.db, jobs.json, jobs.json.bak files, notepad.db, persisted_error_recoveries.jsonl, ticker_heartbeat, usage_audit.jsonl
- Files matching "urgency": ~/.hermes/cron/jobs.json.bak-20261215-okfworkdir, jobs.json.bak-disable-kilo-models, jobs.json.bak-disable-mail
- Output markdown files under ~/.hermes/cron/output/4146a8cc1cca/ matched "urgency" for dates 2026-12-21 through 2026-12-22
- Task ID: cron:4146a8cc1cca:7a42f5fc7fa94055958393383664db57

## Concepts
- cron job management
- urgency search
- hermes cron system

## Files
- `~/.hermes/cron/jobs.json.bak-20261215-okfworkdir`
- `~/.hermes/cron/jobs.json.bak-disable-kilo-models`
- `~/.hermes/cron/jobs.json.bak-disable-mail`
- `~/.hermes/cron/output/4146a8cc1cca/`

_Importance: 4 · Confidence: 1_
