---
type: CommandRun
title: Hermes socket, process, and UI-TUI build inspection
description: Diagnostic check of IPC sockets, python3.1 process 41046 network state, and entry.js build timestamps
resource: agentmemory://observation/obs_mvwot0uv_6248a24fb45f
tags: ["Hermes IPC sockets", "UI-TUI build artifacts", "python network connections", "TypeScript source files", "commandrun"]
timestamp: 2026-10-31T17:40:45.076559+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 3
confidence: 1
---
# Summary

A terminal command inspected Hermes IPC sockets, the python3.1 process 41046 network connections, and modification times of the Hermes UI-TUI build artifacts. The compiled entry.js (12:36) is newer than the projects source files (09:56-09:58), indicating a recent build after source edits. The python process maintains active HTTPS connections and listens locally on port 54331.

## Facts
- Hermes gateway socket exists at /Users/davec/.hermes/gateway.sock, owned by davec:staff
- A Hermes RPC socket exists at /tmp/hermes_rpc_f1c507e9ec8d472fa61e7f74ce12f9b1.sock
- Python process 41046 (davec) listens on TCP localhost:54331 and holds multiple ESTABLISHED HTTPS connections to external IPs
- dist/entry.js was built at 2026-10-31 12:36:48, newer than projects.ts (09:58:06) and domain/projects.ts (09:56:57)

## Concepts
- Hermes IPC sockets
- UI-TUI build artifacts
- python network connections
- TypeScript source files

## Files
- `/Users/davec/.hermes/gateway.sock`
- `/tmp/hermes_rpc_f1c507e9ec8d472fa61e7f74ce12f9b1.sock`
- `/Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/projects.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/domain/projects.ts`

_Importance: 3 · Confidence: 1_
