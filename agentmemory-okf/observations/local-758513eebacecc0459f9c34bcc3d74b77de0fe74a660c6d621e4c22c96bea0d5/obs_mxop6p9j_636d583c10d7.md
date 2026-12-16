---
type: CommandRun
title: List scheduled cron jobs via Hermes
description: Executing hermes cron list --profile default
resource: agentmemory://observation/obs_mxop6p9j_636d583c10d7
tags: ["cron jobs", "scheduled tasks", "gateway restart", "RuntimeStoreError", "hermes cron", "commandrun"]
timestamp: 2026-12-15T12:48:38.503559+00:00
source: agentmemory
session_id: local-758513eebacecc0459f9c34bcc3d74b77de0fe74a660c6d621e4c22c96bea0d5
importance: 4
confidence: 1
---
# Summary

The user listed the active scheduled jobs using the Hermes CLI. The output reveals a potential system inconsistency where gateways need a restart after an update, and several jobs have experienced transient errors or configuration issues.

## Facts
- A warning indicates a previous `hermes update` was not followed by a gateway restart, potentially causing mixed sys.modules.
- Multiple active jobs exist: Daily Unfinished-Session Audit, agentmemory-okf-mirror, hermes-conversations-okf-mirror, nightly-okf-index, Morning briefing, and Important-mail monitor.
- Recent failures noted: RuntimeStoreError (invalid_params) for mirror jobs and a [blocked_config] error for Morning briefing due to missing google_token.json.
- Jobs use various delivery methods including local, email, and bot-chat.

## Concepts
- cron jobs
- scheduled tasks
- gateway restart
- RuntimeStoreError
- hermes cron

## Files
- `unfinished_session_audit.py`
- `google_token.json`

_Importance: 4 · Confidence: 1_
