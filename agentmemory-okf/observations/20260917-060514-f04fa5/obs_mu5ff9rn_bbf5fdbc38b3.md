---
type: FileRead
title: Read gateway_migrate.py
description: Examining the migration logic for Hermes gateway multiplexing
resource: agentmemory://observation/obs_mu5ff9rn_bbf5fdbc38b3
tags: ["gateway multiplexing", "migration path", "table-driven preflight", "service management (systemd/launchd)", "fileread"]
timestamp: 2026-09-17T11:08:37.808180+00:00
source: agentmemory
session_id: 20260917_060514_f04fa5
importance: 5
confidence: 1
---
# Summary

I read the `gateway_migrate.py` file to understand how Hermes handles the transition from standalone per-profile gateways to a multiplexed architecture. The code defines data structures for tracking existing profile footprints and planning the migration process.

## Facts
- The script handles migration from per-profile standalone gateways to a multiplexed default gateway.
- It uses a table-driven preflight check reusing GatewayRunner conflict logic.
- Migration is triggered via `hermes gateway migrate --multiplex` or automatically via `hermes update`.
- `ProfileGateway` dataclass tracks PID, services (systemd/launchd), user/UID, and runtime home.
- Uses `gateway_migration.json` as a manifest name.

## Concepts
- gateway multiplexing
- migration path
- table-driven preflight
- service management (systemd/launchd)

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_migrate.py`

_Importance: 5 · Confidence: 1_
