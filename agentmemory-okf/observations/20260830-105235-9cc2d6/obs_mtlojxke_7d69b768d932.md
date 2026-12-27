---
type: CommandRun
title: Probed Hermes gateway JSON-RPC supported verbs
description: Unix socket gateway advertises only identify, pause-for-update, and status
resource: agentmemory://observation/obs_mtlojxke_7d69b768d932
tags: ["JSON-RPC", "Unix domain socket", "netcat", "Hermes gateway", "RPC verb discovery", "commandrun"]
timestamp: 2026-09-03T15:28:48.299989+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

A terminal probe sent JSON-RPC payloads to the Hermes gateway over a Unix domain socket. The gateway advertised only identify, pause-for-update, and status, while both probes returned an unknown verb error with protocol 1. This suggests the socket is not a general chat or send endpoint and clients should target the narrow verb set.

## Facts
- Command sent JSON-RPC status and list_verbs requests through netcat to /Users/davec/.hermes/gateway.sock using nc -U.
- Both responses returned ok false and error "unknown verb: None" with protocol 1.
- The gateway listed supported_verbs as ["identify", "pause-for-update", "status"] for both requests.
- The command exited with code 0 and no stderr error.

## Concepts
- JSON-RPC
- Unix domain socket
- netcat
- Hermes gateway
- RPC verb discovery

## Files
- `/Users/davec/.hermes/gateway.sock`

_Importance: 4 · Confidence: 1_
