---
type: CommandRun
title: Inspected Hermes connection types and switcher labels
description: Terminal grep in apps/desktop looked at TypeScript connection interfaces and UI label usage.
resource: agentmemory://observation/obs_muo1xwd0_8cd5f486fc45
tags: ["TypeScript interface", "connection switching", "remote connection modes", "UI accessibility labels", "commandrun"]
timestamp: 2026-09-30T11:58:49.449954+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

The agent inspected connection model types and the chat sidebar connection switcher to understand how connections are labeled and typed. The main interface was found, but the shared package path used for ConnectionState was incorrect, so that part remains unverified.

## Facts
- HermesConnection is declared at src/global.d.ts:918 with fields baseUrl, customWindowControls, darwinMajor, isFullscreen, isMaximized, mode, authMode, remoteHost, remoteIdentity, remoteKind, remoteHermesVersion, nativeOverlayWidth, source, token, wsUrl, logs, and optional profile.
- The comment says mode is the live resolved connection mode and only 'local' or 'remote'; a 'cloud' saved-config entry resolves to a remote connection, so mode never carries 'cloud'.
- authMode is 'oauth' or 'token'; remoteKind is 'cloud', 'ssh', or 'url'; source is 'env', 'local', or 'settings'; profile is set for pool/non-primary backends.
- connection-switcher.tsx uses connection.label at lines 103 and 285, and builds aria-label values including activeConnection.label at line 249 and a settings connections title at line 121.
- A ManageGatewaysLabel component at lines 272-276 renders a settings-gear Codicon and truncated label text.
- The third grep for type ConnectionState in ../../packages/shared/src failed because that path does not exist from the current directory.

## Concepts
- TypeScript interface
- connection switching
- remote connection modes
- UI accessibility labels

## Files
- `src/global.d.ts`
- `src/app/chat/sidebar/connection-switcher.tsx`
- `../../packages/shared/src`

_Importance: 4 · Confidence: 1_
