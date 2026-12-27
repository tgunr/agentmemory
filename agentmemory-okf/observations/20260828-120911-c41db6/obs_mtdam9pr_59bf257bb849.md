---
type: FileRead
title: SSH connection argument builders in electron ssh-connection.ts
description: Read lines 195-319 of /Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-connection.ts
resource: agentmemory://observation/obs_mtdam9pr_59bf257bb849
tags: ["SSH ControlMaster multiplexing", "SSH CLI argument construction", "local port forwarding 127.0.0.1 binding", "fileread"]
timestamp: 2026-08-28T18:36:33.325584+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Read a section of ssh-connection.ts containing functions that construct ssh CLI arguments for exec, control/master operations, interactive terminals, and port forwarding. The code implements POSIX ControlMaster connection multiplexing with a Windows fallback, hardens connections with BatchMode and accept-new host key checking, and binds local forwarding to 127.0.0.1 for security.

## Facts
- baseSshOptions builds shared ssh flags; when controlPath is set (POSIX) it adds ControlPath, ControlMaster=auto, ControlPersist; on Windows OpenSSH (no mux sockets) mux args are empty
- Common ssh options across all paths: BatchMode=yes, StrictHostKeyChecking=accept-new, ExitOnForwardFailure=yes, ConnectTimeout derived from connectTimeoutMs
- hostArgs adds -p for non-22 ports and -i keyPath after validateKeyPath(keyPath)
- buildMasterArgs uses -M -N -f to background the master ssh process so spawn resolves once the connection is established
- buildInteractiveSshArgs uses -tt and reuses the ControlMaster socket so no new auth handshake occurs; marked interim until the dashboard /api/terminal WebSocket lands
- forwardSpec binds local end to 127.0.0.1 only, never 0.0.0.0, to avoid re-exposing the remote dashboard to the client's LAN
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-connection.ts

## Concepts
- SSH ControlMaster multiplexing
- SSH CLI argument construction
- local port forwarding 127.0.0.1 binding

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/ssh-connection.ts`

_Importance: 5 · Confidence: 1_
