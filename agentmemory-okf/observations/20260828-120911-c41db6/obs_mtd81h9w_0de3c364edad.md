---
type: FileRead
title: Read connection-registry.ts
description: /Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-registry.ts
resource: agentmemory://observation/obs_mtd81h9w_0de3c364edad
tags: ["connection registry", "TypeScript interfaces", "electron-free module", "quarantined entries", "fileread"]
timestamp: 2026-08-28T17:24:24.112332+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Read the connection registry module, which is the v2 successor to the single global mode + remote block in connection.json. It provides pure, electron-free TypeScript helpers for managing named agent sources (local runtime, remote gateways, cloud instances, SSH hosts) with strong typing and quarantine support for corrupt entries.

## Facts
- File defines REGISTRY_VERSION = 2 and LOCAL_CONNECTION_ID = 'local'
- ConnectionKind type: 'cloud' | 'local' | 'remote' | 'ssh'
- RegistryConnection interface includes id, kind, label, url, authMode, token, headers, org, host, user, port, keyPath, remoteHermesPath, remoteProfile
- QuarantinedRegistryEntry preserves malformed entries verbatim instead of dropping them
- Design rules: registry-unique case-insensitive labels, exactly one local connection always present, primary removal retargets to local
- Module is pure/electron-free so it unit-tests with node --test; imports from ./connection-config and ./connection-route-identity
- Content truncated at line ~90 during read

## Concepts
- connection registry
- TypeScript interfaces
- electron-free module
- quarantined entries

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-registry.ts`

_Importance: 5 · Confidence: 1_
