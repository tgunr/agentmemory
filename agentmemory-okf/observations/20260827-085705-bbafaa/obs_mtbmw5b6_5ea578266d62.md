---
type: CommandRun
title: launchctl kickstart of ai.hermes.gateway failed - service not found
description: Attempted to restart hermes gateway launchd service
resource: agentmemory://observation/obs_mtbmw5b6_5ea578266d62
tags: ["launchd", "hermes gateway", "service management", "commandrun"]
timestamp: 2026-08-27T14:44:37.215540+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

Attempted to restart the ai.hermes.gateway launchd service with launchctl kickstart -k, but the service is not registered in the user domain for uid 501, causing the kickstart to fail with exit code 113.

## Facts
- Command run: launchctl kickstart -k "user/501/ai.hermes.gateway"
- Result: service "ai.hermes.gateway" not found in domain for uid 501
- Exit code 113
- Command was flagged for stopping/restarting hermes launchd service and auto-approved by smart approval

## Concepts
- launchd
- hermes gateway
- service management

_Importance: 5 · Confidence: 1_
