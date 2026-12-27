---
type: FileRead
title: Read SSH connection argument builders in ssh-connection.ts
description: Lines 251-380 of /Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-connection.ts
resource: agentmemory://observation/obs_mtdaj766_b7ccc0b00cb1
tags: ["SSH argument building", "SSH error classification", "TypeScript", "fileread"]
timestamp: 2026-08-28T18:34:10.059552+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 2
confidence: 1
---
# Summary

Read lines 251-380 of ssh-connection.ts revealing SSH argument construction and error classification logic. The file defines how control master, control operations, and interactive SSH sessions are built, plus a regex-based SSH error classifier used for UI error messages. Security detail: local port forwarding is bound to 127.0.0.1 only.

## Facts
- Functions buildControlArgs, buildMasterArgs, and buildInteractiveSshArgs construct SSH CLI argument arrays using baseSshOptions, hostArgs, and target helpers
- forwardSpec returns tunnel spec string bound to 127.0.0.1 only to avoid re-exposing remote dashboard to the client LAN
- SSH_ERROR constants: UNREACHABLE, AUTH_FAILED, HOST_KEY_CHANGED, TIMEOUT, UNKNOWN
- classifySshError checks host-key-change patterns before generic auth patterns, then network unreachable patterns
- buildInteractiveSshArgs reuses existing ControlMaster socket for INTERIM remote terminal, no new auth handshake
- NOTE(remote-terminal): interim path until dashboard /api/terminal WebSocket lands per specs/desktop-remote-terminal.md; delete this path then

## Concepts
- SSH argument building
- SSH error classification
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-connection.ts`

_Importance: 2 · Confidence: 1_
