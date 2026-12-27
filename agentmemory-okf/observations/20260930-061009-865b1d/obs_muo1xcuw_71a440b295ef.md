---
type: CommandRun
title: Located connection atom in session store
description: Desktop app session store grep for connection atom state
resource: agentmemory://observation/obs_muo1xcuw_71a440b295ef
tags: ["atom-based state management", "session store", "connection state", "TypeScript", "commandrun"]
timestamp: 2026-09-30T11:58:24.334471+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 2
confidence: 1
---
# Summary

A terminal grep inspected the desktop app's session store to locate connection state handling. The store exports a nullable HermesConnection atom plus a gateway state atom and a setter that accepts an Updater for the nullable connection. This identifies the main state location for later edits or investigation.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop and searched src/store/session.ts.
- src/store/session.ts contains 1,846 lines.
- No output was returned for the grep pattern export const .connection. = atom.
- Line 46 defines composerScopeForConnection(connection: HermesConnection | null): string | null.
- Line 330 defines workspaceCwdKey(connection: HermesConnection | null = $connection.get()): string | null.
- Line 951 exports const $connection = atom<HermesConnection | null>(null).
- Line 952 exports const $gatewayState = atom<ConnectionState>('idle').
- Line 1464 defines setConnection(next: Updater<HermesConnection | null>) => {.

## Concepts
- atom-based state management
- session store
- connection state
- TypeScript

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 2 · Confidence: 1_
