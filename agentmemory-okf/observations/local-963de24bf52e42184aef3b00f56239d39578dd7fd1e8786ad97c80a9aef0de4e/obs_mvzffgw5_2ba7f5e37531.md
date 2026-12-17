---
type: discovery
title: Search for deep-linking and protocol handlers
description: Investigating hermes:// protocol usage and URL handling implementation
resource: agentmemory://observation/obs_mvzffgw5_2ba7f5e37531
tags: ["deep-linking", "custom protocol handler", "Electron IPC", "URL schemes", "discovery"]
timestamp: 2026-11-02T15:41:34.652869+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 5
confidence: 1
---
# Summary

Executed multiple grep commands to locate references to the hermes:// custom protocol and deep-linking logic. Identified key files in the desktop Electron application responsible for handling URL schemes and protocol registration.

## Facts
- The 'hermes://' protocol is used in several files, including tools/connectors/gateway/wire.py and various documentation files.
- Deep-link implementation is visible in ./apps/desktop/electron/deep-link-protocol.ts and ./apps/desktop/electron/main.ts.
- Electron-based desktop integration uses 'open-url' patterns for protocol handling.
- The search for 'resume' in hermes/*.py failed because hermes/ is not a directory.

## Concepts
- deep-linking
- custom protocol handler
- Electron IPC
- URL schemes

## Files
- `./tools/connectors/gateway/wire.py`
- `./apps/desktop/electron/deep-link-protocol.ts`
- `./apps/desktop/electron/main.ts`

_Importance: 5 · Confidence: 1_
