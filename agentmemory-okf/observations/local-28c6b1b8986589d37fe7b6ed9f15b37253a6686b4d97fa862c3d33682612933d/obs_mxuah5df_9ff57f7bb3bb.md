---
type: CommandRun
title: Searched Hermes desktop app for protocol handling code
description: grep for hermes://, setAsDefaultProtocolClient, and protocol references in electron/ and src
resource: agentmemory://observation/obs_mxuah5df_9ff57f7bb3bb
tags: ["protocol handling", "electron IPC", "custom URL scheme hermes://", "gateway socket communication", "commandrun"]
timestamp: 2026-12-19T10:43:28.755561+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

A terminal grep command was executed in the Hermes desktop app directory to locate all protocol handling code. The search revealed extensive use of protocol version 1 for native IPC communication, with version 2 explicitly rejected, plus references to the hermes:// custom URL scheme and backend URL protocol validation. This maps out the protocol layer used between the Electron frontend and local gateways.

## Facts
- Command searched electron/*, src, and package.json for protocol-related strings in .ts/.tsx/.json files
- Protocol version 1 supports purposes: native-http, native-profile-create, native-profile-registry, interactive
- Protocol version 2 returns null from parseTicketsProbe (unsupported/rejected)
- electron/gateway-endpoint.ts defines runtime_protocol: number field
- electron/backend-api-url.ts throws "Unsupported Hermes backend URL protocol" error
- electron/mac-deferred-lock.test.ts references hermes://blueprint/x custom URL scheme
- electron/local-gateway.ts sends session-ticket verb with protocol: 1 over socket

## Concepts
- protocol handling
- electron IPC
- custom URL scheme hermes://
- gateway socket communication

## Files
- `electron/gateway-endpoint.ts`
- `electron/ssh-gateway-attach.test.ts`
- `electron/local-gateway-python.test.ts`
- `electron/local-gateway-python-bundled.test.ts`
- `electron/local-gateway.ts`
- `electron/backend-api-url.ts`
- `electron/primary-backend-startup.test.ts`
- `electron/mac-deferred-lock.test.ts`
- `electron/updater/linux-feed.test.ts`

_Importance: 5 · Confidence: 1_
