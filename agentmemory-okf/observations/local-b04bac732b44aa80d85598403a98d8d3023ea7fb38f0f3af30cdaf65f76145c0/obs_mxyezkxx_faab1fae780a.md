---
type: discovery
title: Hermes Gateway Service skill documentation viewed
description: skill_view for hermes-gateway-service
resource: agentmemory://observation/obs_mxyezkxx_faab1fae780a
tags: ["systemd user unit", "Telegram bot token conflict", "hermes gateway", "webapp lifecycle", "discovery"]
timestamp: 2026-12-22T08:00:51.909894+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-gateway-service skill documentation, which covers restarting the systemd user unit hermes-gateway.service, fixing Telegram bot token conflicts, and managing the webapp lifecycle on port 9120. The skill distinguishes between the gateway, dashboard, and webapp components and provides procedures for stopping the webapp via config changes and gateway restart.

## Facts
- Skill name: hermes-gateway-service, version 1.0.0, author davec, license MIT
- Description: Restart the gateway or fix Telegram bot-token conflicts
- Tags: hermes, gateway, telegram, systemd, troubleshooting
- Systemd user unit: hermes-gateway.service (user 501, linger enabled), configured from ~/.hermes/config.yaml
- Commands: hermes gateway status, hermes gateway restart, systemctl --user enable/is-enabled hermes-gateway.service
- Webapp runs inside gateway process on 127.0.0.1:9120 when webapp.enabled: true
- Deprecated dashboard is separate process hermes-dashboard.service on 0.0.0.0:9119
- Telegram conflict error: Conflict: terminated by other getUpdates request

## Concepts
- systemd user unit
- Telegram bot token conflict
- hermes gateway
- webapp lifecycle

## Files
- `~/.hermes/config.yaml`
- `hermes-gateway.service`

_Importance: 5 · Confidence: 1_
