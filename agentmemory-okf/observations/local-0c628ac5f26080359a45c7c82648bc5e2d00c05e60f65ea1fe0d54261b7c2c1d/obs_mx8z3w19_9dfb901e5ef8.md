---
type: FileRead
title: Read Lifecycle Guard Details
description: Examining regex patterns and launchd configurations for Hermes Gateway
resource: agentmemory://observation/obs_mx8z3w19_9dfb901e5ef8
tags: ["regex lifecycle guard", "launchd plist configuration", "KeepAlive mechanism", "Samba mount detection", "launchctl environment management", "fileread"]
timestamp: 2026-12-04T12:42:04.653221+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 7
confidence: 1
---
# Summary

The agent retrieved technical documentation regarding the "hermes-gateway-control" skill. This file contains critical regex patterns for command blocking, launchd plist configurations, and verified procedures for clearing the TERMINAL_CWD leak.

## Facts
- The lifecycle guard regex (from cron/lifecycle_guard.py) blocks commands containing "hermes gateway restart|stop", specific "launchctl" commands, "systemctl" commands, and "pkill" patterns.
- launchd plist `ai.hermes.gateway.plist` has `KeepAlive` set to true, meaning the gateway restarts automatically upon any exit.
- Samba mounts are identified via `lsof` device numbers; non-local APFS (not major 1) indicates a network/SMB mount.
- The `TERMINAL_CWD` leak is located in the session launchd domain, not the plist itself.

## Concepts
- regex lifecycle guard
- launchd plist configuration
- KeepAlive mechanism
- Samba mount detection
- launchctl environment management

## Files
- `references/lifecycle-guard-details.md`

_Importance: 7 · Confidence: 1_
