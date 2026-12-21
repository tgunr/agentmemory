---
type: CommandRun
title: Inspect Hermes config and cron directory
description: Terminal grep of ~/.hermes/config.yaml and listing of ~/.hermes/cron
resource: agentmemory://observation/obs_mxv0u96b_fc5128fac8aa
tags: ["configuration inspection", "cron job management", "Hermes configuration", "terminal command execution", "commandrun"]
timestamp: 2026-12-19T23:01:30.227431+00:00
source: agentmemory
session_id: local-52658df30f1b56228f49e04502e416f05ec4e462aae008b9823a54ce54d5f116
importance: 4
confidence: 1
---
# Summary

A terminal command searched ~/.hermes/config.yaml for location/weather/timezone settings and listed the contents of ~/.hermes/cron. The config revealed platform settings, model assignments, and supported platform integrations, while the cron directory contained job databases, state files, triage records, and backup files for scheduled task management.

## Facts
- Command: grep -riE "location|city|timezone|lat|lon|weather" ~/.hermes/config.yaml 2>/dev/null | head -20; ls ~/.hermes/cron 2>/dev/null | head -30
- Exit code: 0, status: ok, duration: 140ms
- Task ID: cron:579965e2d62f:51da55c9d1694490876af2e6a2e84bbb
- Tool call ID: call_a9adea4d2eff
- Config shows platforms section with skin: slate, tool_progress_grouping: accumulate, model: subq-savant-latest
- Platform models include meituan/longcat-2.5-preview:free
- Listed platforms: discord-platform, google_chat-platform, homeassistant-platform, irc-platform, line-platform, mattermost-platform, ntfy-platform, photon-platform, simplex-platform
- Cron directory contains: deliveries.db, dispatch_held.json, email-inbox-triage, jobs.json, executions.db, notepad.db, usage_audit.jsonl, ticker_heartbeat, and multiple jobs.json.bak files

## Concepts
- configuration inspection
- cron job management
- Hermes configuration
- terminal command execution

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/cron`

_Importance: 4 · Confidence: 1_
