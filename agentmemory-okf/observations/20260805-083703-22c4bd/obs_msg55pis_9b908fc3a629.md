---
type: CommandRun
title: Grep Hermes desktop bundle for /api/todos and /api/crons route references
description: Checked extracted asar assets to determine whether desktop app calls todo/cron endpoints or a generic RPC gateway
resource: agentmemory://observation/obs_msg55pis_9b908fc3a629
tags: ["API route detection in desktop bundles", "asar extraction", "minified JavaScript grep", "RPC gateway vs REST endpoints", "Hermes desktop app", "commandrun"]
timestamp: 2026-08-05T13:47:18.691198+00:00
source: agentmemory
session_id: 20260805_083703_22c4bd
importance: 3
confidence: 1
---
# Summary

The grep investigated whether the Hermes desktop frontend references REST paths for todos or crons, which would reveal backend API endpoints. Results suggest the desktop does not hardcode /api/todos or /api/crons, instead likely invoking a generic IPC/RPC mechanism or native bridge. This matters for mapping the real API surface rather than guessing route names from the backend.

## Facts
- Grepping /tmp/hermes-asar-extract/dist/assets/*.js for api/todos, api/crons, api/kanban, /todos, /crons returned zero matches — no hardcoded REST route references for those data types
- The only hits for rpc/hermes:api/invoke patterns came from minified library code (onig regex scanner and WebAssembly instantiation internals), not an application-level gateway endpoint
- Search used single-quoted patterns with grep -rhoi and uniq -c; output was truncated after a large minified blob, but no app route strings appeared before it

## Concepts
- API route detection in desktop bundles
- asar extraction
- minified JavaScript grep
- RPC gateway vs REST endpoints
- Hermes desktop app

## Files
- `/tmp/hermes-asar-extract/dist/assets`

_Importance: 3 · Confidence: 1_
