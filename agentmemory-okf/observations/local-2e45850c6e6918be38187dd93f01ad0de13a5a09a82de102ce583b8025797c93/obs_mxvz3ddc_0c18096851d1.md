---
type: CommandRun
title: Explored Hermes cron and state directories
description: Terminal command listing ~/.hermes/cron and ~/.hermes/state contents
resource: agentmemory://observation/obs_mxvz3ddc_0c18096851d1
tags: ["cron jobs", "hermes state directory", "email-inbox-triage", "commandrun"]
timestamp: 2026-12-20T15:00:22.512443+00:00
source: agentmemory
session_id: local-2e45850c6e6918be38187dd93f01ad0de13a5a09a82de102ce583b8025797c93
importance: 3
confidence: 1
---
# Summary

A terminal command explored the Hermes automation directories, listing ~/.hermes/cron and ~/.hermes/state and grepping for inbox-triage-related cron jobs. The output revealed lock files, heartbeat files, gateway lifecycle/socket files, jobs.json backups (including disable-mail and disable-kilo-models variants), and several dated markdown cron output files for an email-inbox-triage task from December 19-20, 2026.

## Facts
- Command: ls -la ~/.hermes/cron 2>/dev/null | head; ls ~/.hermes/state 2>/dev/null | head; grep -rl "email-inbox-triage\|inbox-triage" ~/.hermes/cron 2>/dev/null | head
- Exit code 0, no error, duration 304ms
- ~/.hermes/cron contains .fire-*.lock files, dashboard_clients.heartbeat, gateway.heartbeat, gateway.lifecycle.json, gateway.loop-tick socket, rich_sent_index.json, travel-ledger
- ~/.hermes/state contains dashboard_clients.heartbeat, gateway.heartbeat, gateway.lifecycle.json, gateway.loop-tick.29161.sock, rich_sent_index.json, travel-ledger
- jobs.json backups found: bak-20261215-okfworkdir, bak-disable-kilo-models, bak-disable-mail
- Inbox-triage cron output markdown files found dated 2026-12-19 and 2026-12-20 under /Users/davec/.hermes/cron/output/4146a8cc1cca/
- Task ID: cron:4146a8cc1cca:9160e4edf5834e80b9193134a469bf9c

## Concepts
- cron jobs
- hermes state directory
- email-inbox-triage

## Files
- `~/.hermes/cron`
- `~/.hermes/state`
- `/Users/davec/.hermes/cron/jobs.json.bak-20261215-okfworkdir`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-kilo-models`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-mail`
- `/Users/davec/.hermes/cron/output/4146a8cc1cca/2026-12-20_05-30-43.md`

_Importance: 3 · Confidence: 1_
