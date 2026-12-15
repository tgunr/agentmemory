---
type: CommandRun
title: Edit and inspect Hermes cron job
description: Modifying job a9b330e497a5 and checking cron CLI help
resource: agentmemory://observation/obs_mxnlv2oc_7ad1eeaf4eee
tags: ["cron job management", "gateway restart", "module mismatch", "hermes cron", "commandrun"]
timestamp: 2026-12-14T18:27:50.988335+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 5
confidence: 1
---
# Summary

The user cleared all skills from the "Morning briefing" cron job (a9b330e497a5). The command execution revealed a critical warning that running gateways need a restart to avoid module mismatch issues.

## Facts
- Job ID a9b330e497a5 ("Morning briefing") was updated to have no skills.
- System warning indicates a previous `hermes update` was not followed by a gateway restart.
- Gateways may be serving mixed `sys.modules` due to the pending restart.
- `hermes cron run` requires a job_id and supports an `--accept-hooks` flag.

## Concepts
- cron job management
- gateway restart
- module mismatch
- hermes cron

## Files
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
