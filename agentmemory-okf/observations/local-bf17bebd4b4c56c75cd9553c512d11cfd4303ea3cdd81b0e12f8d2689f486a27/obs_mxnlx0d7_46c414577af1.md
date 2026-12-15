---
type: discovery
title: Inspect Hermes cron job configuration
description: Analyzing job 'a9b330e497a5' (Morning briefing)
resource: agentmemory://observation/obs_mxnlx0d7_46c414577af1
tags: ["cron job configuration", "skill dependency error", "credential management", "google-workspace skill", "discovery"]
timestamp: 2026-12-14T18:29:21.307538+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 5
confidence: 1
---
# Summary

The user executed code to inspect a specific job configuration in the Hermes cron system. The inspection revealed that the 'Morning briefing' job is failing because the 'google-workspace' skill is missing required credential files.

## Facts
- Job ID: a9b330e497a5
- Job Name: Morning briefing
- Schedule: cron '0 8 * * *'
- Model used: kilo-auto/frontier
- Last failure reason: [blocked_config] attached skill 'google-workspace' is not ready due to missing google_token.json and google_client_secret.json
- Delivery targets: email, bot-chat:default

## Concepts
- cron job configuration
- skill dependency error
- credential management
- google-workspace skill

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
