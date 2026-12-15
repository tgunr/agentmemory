---
type: CommandRun
title: Check Telegram configuration and gateway status
description: Searching for Telegram environment variables and verifying gateway health
resource: agentmemory://observation/obs_mxnhb29k_4fdeb4545f17
tags: ["environment variable configuration", "credential conflict", "service management", "Hermes gateway", "commandrun"]
timestamp: 2026-12-14T16:20:18.872425+00:00
source: agentmemory
session_id: local-c42f16385ea7b8aca2700353981a217f7652d0652099c5f194770fe853b8ef3d
importance: 6
confidence: 1
---
# Summary

The command inspected the system for Telegram-related environment variables and checked the Hermes gateway status. It revealed that the gateway is running on old code following an update and identified credential duplication across multiple profiles ('default', 'cc', and 'designer').

## Facts
- Grep found no occurrences of TELEGRAM_BOT_TOKEN, ALLOWED_USERS, or HOME_CHANNEL in ~/.hermes/.env or profiles.
- Gateway is running manually (PID: 92365) rather than as a system service.
- A previous `hermes update` was completed but the gateway was not restarted.
- Credential conflict: Profile 'default' shares Telegram credentials with 'cc'.
- Credential conflict: Profile 'default' shares Telegram credentials with 'designer'.

## Concepts
- environment variable configuration
- credential conflict
- service management
- Hermes gateway

## Files
- `~/.hermes/.env`
- `~/.hermes/profiles/*/.env`

_Importance: 6 · Confidence: 1_
