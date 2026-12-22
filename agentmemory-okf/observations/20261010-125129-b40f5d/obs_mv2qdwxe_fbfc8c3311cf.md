---
type: CommandRun
title: Hermes CDP verification failed: ECONNREFUSED on port 9333
description: Ran modified hermes-verify-cdp.cjs from /Users/davec/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mv2qdwxe_fbfc8c3311cf
tags: ["CDP (Chrome DevTools Protocol) verification", "ECONNREFUSED WebSocket connection", "Node.js script execution", "commandrun"]
timestamp: 2026-10-10T18:31:54.095821+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

The agent patched a ws module path in a temporary CDP verification script and ran it, but the script crashed because nothing was accepting connections on 127.0.0.1:9333. This indicates the Hermes desktop app or its debugging inspector was not running at verification time.

## Facts
- Command used python3 to replace path /Users/davec/.hermes/hermes-agent/apps/desktop/node_modules/ws with /Users/davec/.hermes/hermes-agent/node_modules/ws in /tmp/hermes-verify-cdp.cjs, then executed it with node
- Node.js v26.7.0 threw unhandled error: connect ECONNREFUSED 127.0.0.1:9333
- Exit code was 1; no process was listening on localhost port 9333 (CDP/WebSocket endpoint)
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop

## Concepts
- CDP (Chrome DevTools Protocol) verification
- ECONNREFUSED WebSocket connection
- Node.js script execution

## Files
- `/tmp/hermes-verify-cdp.cjs`

_Importance: 4 · Confidence: 1_
