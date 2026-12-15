---
type: CommandRun
title: Inspect hermes gateway CLI help
description: Checking available commands for the hermes gateway
resource: agentmemory://observation/obs_mxnqh6b2_64a26ada184b
tags: ["CLI interface", "messaging gateway", "service management", "sys.modules consistency", "commandrun"]
timestamp: 2026-12-14T20:37:00.590647+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 3
confidence: 1
---
# Summary

The user executed `hermes gateway --help` to understand the CLI interface. The output reveals the gateway's capability to manage various messaging services and provides instructions for handling updates and service management.

## Facts
- The gateway manages multiple messaging platforms including Telegram, Discord, WhatsApp, and Weixin.
- A warning indicates a previous update may have left gateways running with mixed sys.modules.
- Available subcommands include: run, ensure, attach, service-status, tickets, start, stop, restart, status, install, uninstall, list, setup, migrate-legacy, migrate, enroll.
- The `--accept-hooks` flag allows auto-approving shell hooks.

## Concepts
- CLI interface
- messaging gateway
- service management
- sys.modules consistency

_Importance: 3 · Confidence: 1_
