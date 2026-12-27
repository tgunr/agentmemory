---
type: CommandRun
title: Inspected Hermes cron directories and state files
description: Audit of ~/.hermes/profiles/develop/cron and ~/.hermes/cron
resource: agentmemory://observation/obs_mxvxzg8u_4fa0184ce6a4
tags: ["Hermes cron", "cron job state", "JSON state files", "agentmemory", "hermes_tools terminal", "commandrun"]
timestamp: 2026-12-20T14:29:19.997516+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 2
confidence: 1
---
# Summary

A diagnostic probe inspected Hermes cron metadata and state files in both the develop profile and the shared ~/.hermes/cron area. It revealed runtime/status files and several JSON state files, while the agentmemory search produced no matches.

## Facts
- Executed Python via execute_code using hermes_tools.terminal to inspect Hermes cron storage.
- Listed ~/.hermes/profiles/develop/cron and found executions.db, output, ticker_heartbeat, and ticker_last_success.
- Found cron JSON state files under ~/.hermes/cron: email-triage-state.json, dispatch_held.json, email-inbox-triage.state.json, and jobs.json.
- A grep for agentmemory across cron JSON files returned no matching files, and no JSON files were listed in the develop profile cron directory.
- The search looked for .json, .yaml, and .yml files at maxdepth 2.

## Concepts
- Hermes cron
- cron job state
- JSON state files
- agentmemory
- hermes_tools terminal

## Files
- `/Users/davec/.hermes/profiles/develop/cron/executions.db`
- `/Users/davec/.hermes/profiles/develop/cron/output`
- `/Users/davec/.hermes/profiles/develop/cron/ticker_heartbeat`
- `/Users/davec/.hermes/profiles/develop/cron/ticker_last_success`
- `/Users/davec/.hermes/cron/email-triage-state.json`
- `/Users/davec/.hermes/cron/dispatch_held.json`
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 2 · Confidence: 1_
