---
type: FileRead
title: Read gateway-rpc.ts
description: Examining RPC and REST error handling utilities
resource: agentmemory://observation/obs_mxly40u5_da93d4b34882
tags: ["JSON-RPC", "error handling", "REST API", "IPC bridge", "protocol version mismatch", "fileread"]
timestamp: 2026-12-13T14:35:11.549607+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 3
confidence: 1
---
# Summary

The user read the gateway-rpc.ts file to understand how the system differentiates between transient network errors and terminal capability/routing errors (like missing RPC methods or REST endpoints). This is crucial for determining whether an operation should be retried or treated as a version mismatch.

## Facts
- The file contains utility functions to identify specific types of network/protocol errors.
- isMissingRpcMethod checks for JSON-RPC -32601 error codes or specific message patterns.
- isMissingRestEndpoint identifies 404 errors related to missing API endpoints vs transient failures.
- isUnroutedRestPath distinguishes between missing routes and missing resource IDs (path params).
- isOutOfSyncRpcParams detects version mismatch errors.

## Concepts
- JSON-RPC
- error handling
- REST API
- IPC bridge
- protocol version mismatch

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/gateway-rpc.ts`

_Importance: 3 · Confidence: 1_
