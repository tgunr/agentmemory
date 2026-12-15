---
type: discovery
title: Hermes gateway migration plan and blockers
description: Analysis of migration to multiplex profiles
resource: agentmemory://observation/obs_mu5fkwfq_350344b1f955
tags: ["gateway multiplexing", "profile routing", "telegram bot credential conflict", "multiplex_profiles", "discovery"]
timestamp: 2026-09-17T11:13:00.467644+00:00
source: agentmemory
session_id: 20260917_061236_bf32f5
importance: 8
confidence: 1
---
# Summary

The file contains a migration plan for moving the Hermes gateway to a multiplex mode. It identifies critical configuration conflicts where multiple profiles attempt to use the same Telegram bot token, necessitating a routing-based architectural change.

## Facts
- Current migration requires enabling gateway.multiplex_profiles: true in /Users/davec/.hermes/config.yaml
- Major blocker: Multiple profiles (ai, cc, develop, ollama, ranch, shop, systems) share the same Telegram credential, which is not allowed
- Proposed fix for Telegram conflict: Keep token in 'ai' profile and use gateway.profile_routes to route other profiles' chats
- Gateway PID 96818 is currently being restarted via launchd
- Migration state is recorded in /Users/davec/.hermes/gateway_migration.json

## Concepts
- gateway multiplexing
- profile routing
- telegram bot credential conflict
- multiplex_profiles

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/gateway_migration.json`

_Importance: 8 · Confidence: 1_
