---
type: CommandRun
title: Run Hermes Cron Job Status
description: Checking status and logs for morning briefing job a9b330e497a5
resource: agentmemory://observation/obs_mxnlwvkk_a60ebf0e6204
tags: ["cron job", "gateway restart", "mixed sys.modules", "credential management", "google-workspace skill", "commandrun"]
timestamp: 2026-12-14T18:29:15.092585+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 5
confidence: 1
---
# Summary

Executed terminal commands to check the logs of a specific Hermes cron job. The output revealed a successful recent run but highlighted a dependency failure for Google Workspace skills and a critical warning regarding outdated gateway modules.

## Facts
- The job 'Morning briefing' (a9b330e497a5) succeeded in its most recent run.
- A previous job run failed due to [blocked_config] in the 'google-workspace' skill.
- Missing credential files: google_token.json and google_client_secret.json.
- System warning: A previous `hermes update` was not followed by a gateway restart, potentially causing mixed sys.modules.

## Concepts
- cron job
- gateway restart
- mixed sys.modules
- credential management
- google-workspace skill

## Files
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
