---
type: FileRead
title: Read gateway_migrate.py
description: Examining the multiplex migration logic
resource: agentmemory://observation/obs_mucxauui_2fa14c68af0a
tags: ["multiplex gateway", "topology-based convergence", "idempotent migration", "stateful manifest", "systemd/launchd service management", "fileread"]
timestamp: 2026-09-22T17:03:28.165066+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 7
confidence: 1
---
# Summary

I read the implementation of the gateway migration script to understand how Hermes handles the transition from per-profile gateways to a multiplexed host gateway. The script uses a manifest-driven approach to ensure idempotency and handles failures via a compensator rather than a full rollback command.

## Facts
- The command `hermes gateway migrate --multiplex` converges per-profile gateways onto a single host gateway.
- Convergence is defined by TOPOLOGY: a host is converged when no secondary profile owns a gateway process or supervisor unit.
- The migration is re-runnable; it uses a manifest on disk (`gateway_migration.json`) to resume from partially failed states.
- There is no `--standalone` rollback command; rollback is handled via a `COMPENSATOR` inside `rollback_migration` which restores only the default gateway.
- The `ProfileGateway` dataclass tracks profile name, home directory, PID, installed services (systemd/launchd), and UID.

## Concepts
- multiplex gateway
- topology-based convergence
- idempotent migration
- stateful manifest
- systemd/launchd service management

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_migrate.py`

_Importance: 7 · Confidence: 1_
