---
type: FileRead
title: Inspect Desktop connection registry and HermesConnection types
description: Read global.d.ts lines 1105-1130 and locate HermesConnection references
resource: agentmemory://observation/obs_muo3buat_9b52e59c8696
tags: ["Hermes desktop connection registry", "Electron safeStorage", "TypeScript interface definitions", "session workspace scoping", "connection identity installId", "Desktop connections", "session store", "fileread"]
timestamp: 2026-09-30T12:37:39.744697+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 3
confidence: 1
---
# Summary

The command read the Desktop registry interfaces in global.d.ts and traced HermesConnection usage into the session store. This clarifies how desktop connections, primary selection, launch persistence, secure token storage, and backend identity are modeled, and how session scoping consumes the active connection.

## Facts
- Preceding connection type comment says installId is present once roster enumeration or connection test has seen it; two connections sharing installId represent one physical backend registered under two addresses, used for display-only "Same backend as …" hint in Settings.
- DesktopConnectionsRegistry fields: version: number; primary: string (id of connection owning window/primary backend); launchMode?: 'last-used' | 'primary'; lastUsed?: string; secureTokenStorage: boolean; connections: DesktopRegistryConnection[].
- launchMode defaults to explicit primary to preserve old installs, but users may resume the last successfully opened source.
- lastUsed is the last source successfully opened by Sessions workspace and is optional for compatibility with an older Electron main during rolling app updates.
- secureTokenStorage indicates whether OS-keychain-backed encryption via Electron safeStorage is available; false drives plain-text token opt-in on keyring-less Linux.
- DesktopRegistryConnectionInput has id?: string, present for edits and omitted on create because the main process mints the id; also has kind: DesktopConnectionKind.
- HermesConnection is defined at src/global.d.ts:918.
- src/store/session.ts imports type HermesConnection from '@/global' at line 7.
- HermesConnection is used in composerScopeForConnection(connection: HermesConnection | null): string | null at line 46 and workspaceCwdKey(connection: HermesConnection | null = $connection.get()): string at line 330.

## Concepts
- Hermes desktop connection registry
- Electron safeStorage
- TypeScript interface definitions
- session workspace scoping
- connection identity installId
- Desktop connections
- session store

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/global.d.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 3 · Confidence: 1_
