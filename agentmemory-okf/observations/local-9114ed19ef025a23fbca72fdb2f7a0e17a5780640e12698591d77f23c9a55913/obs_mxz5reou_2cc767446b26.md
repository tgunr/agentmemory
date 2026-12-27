---
type: CommandRun
title: Inspect hermes cache and triage state files
description: Terminal command listing ~/.hermes/cache, triage/inbox state files, and ~/.hermes/cron
resource: agentmemory://observation/obs_mxz5reou_2cc767446b26
tags: ["command-line inspection", "email triage state", "hermes cron jobs", "estado de triaje de correo", "commandrun"]
timestamp: 2026-12-22T20:30:20.190324+00:00
source: agentmemory
session_id: local-9114ed19ef025a23fbca72fdb2f7a0e17a5780640e12698591d77f23c9a55913
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Hermes agent's cache directory, located email/mail triage state files and lastrun markers under ~/.hermes and ~/.hermes/cron, and listed cron job artifacts. The command succeeded, revealing email triage state management, plugin catalog entries, and cron databases (deliveries.db, executions.db) used for scheduled triage runs.

## Facts
- Tool: terminal, call ID call_5d0d21251fad21783e2fa7d2, task ID cron:4146a8cc1cca:e0944cc3249b45048cf2ef67c5710852, status ok, exit code 0, duration 512ms
- ~/.hermes/cache contains mcp_schema_cache tmp files, audio/, banner_snapshot.json, blocked-scripts/, browser/, browser-use/, computer_use/, and default-plugins lock/rerun/result/settled files
- Triage state files found: ~/.hermes/email-triage-state.json, ~/.hermes/email-triage-lastrun.txt(.bak), ~/.hermes/mail-triage-state.json(.bak-20261219), ~/.hermes/hermes-agent/plugin-catalog/triage.yaml
- Cron directory contains: admissions, catch_up_occurrences, deliveries.db, dispatch_held.json, email-inbox-triage, email-inbox-triage.state.json, email-triage-lastrun, email-triage-state.json, executions.db, inbox_triage_lastrun
- Email triage skill located at ~/.hermes/skills/email/email-inbox-triage

## Concepts
- command-line inspection
- email triage state
- hermes cron jobs
- estado de triaje de correo

## Files
- `~/.hermes/cache`
- `~/.hermes/email-triage-state.json`
- `~/.hermes/mail-triage-state.json`
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/cron/email-inbox-triage.state.json`
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/executions.db`

_Importance: 4 · Confidence: 1_
