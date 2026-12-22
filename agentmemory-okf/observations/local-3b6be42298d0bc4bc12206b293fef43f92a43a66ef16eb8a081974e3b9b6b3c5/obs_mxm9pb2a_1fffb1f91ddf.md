---
type: FileRead
title: Read connection-sockets.ts state management module
description: Tool read_file on desktop app store file
resource: agentmemory://observation/obs_mxm9pb2a_1fffb1f91ddf
tags: ["nanostores atom", "connection socket state tracking", "WebSocket connection state management", "fileread"]
timestamp: 2026-12-13T19:59:40.354353+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

The agent read connection-sockets.ts, a TypeScript module that tracks live pooled WebSocket states per saved connection using nanostores. It maintains separate live and settled maps, merges them by rank on publish, and exposes reportConnectionSocket and retireConnectionSocket to update state as sockets connect or tear down.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connection-sockets.ts
- Defines ConnectionSocketState type: 'closed' | 'connecting' | 'open'
- Exports $connectionSockets nanostores atom of Readonly<Record<string, ConnectionSocketState>>
- reportConnectionSocket(socket, connectionId, state) updates live socket reports and publishes merged state
- retireConnectionSocket(socket) removes torn-down socket and preserves last settled state per connection
- live Map keyed by socket object (not scope) so redial replaces scope entry without erasing new report
- SOCKET_STATE maps ConnectionState to ConnectionSocketState; error maps to 'closed'
- publish() merges settled and live states using RANK (closed=0, connecting=1, open=2) to pick highest state per connection

## Concepts
- nanostores atom
- connection socket state tracking
- WebSocket connection state management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connection-sockets.ts`

_Importance: 3 · Confidence: 1_
