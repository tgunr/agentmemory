---
type: CommandRun
title: Search for security and authentication keywords in viewer server
description: grep scan of /Volumes/AI/agentmemory/src/viewer/server.ts
resource: agentmemory://observation/obs_mrxfd2i1_f4287524a14d
tags: ["bearer authentication", "timing-safe comparison", "reverse proxy security", "AGENTMEMORY_SECRET", "commandrun"]
timestamp: 2026-07-23T11:25:20.996077+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 6
confidence: 1
---
# Summary

The search identified how authentication and secrets are handled in the viewer server. It confirms that the server acts as a proxy using bearer tokens and relies on AGENTMEMORY_SECRET for security when bound to non-loopback interfaces.

## Facts
- The viewer server uses a bearer token mechanism for authentication via AGENTMEMORY_SECRET.
- When AGENTMEMORY_VIEWER_HOST is set, the server requires a secret to function as a bearer-authorized proxy.
- Authentication is implemented using timingSafeCompare to prevent timing attacks.
- A variable viewerSkipped is used to manage viewer state, likely during hot-reloads or error recovery.
- The server proxies requests to a local REST API using the secret in the Authorization header.

## Concepts
- bearer authentication
- timing-safe comparison
- reverse proxy security
- AGENTMEMORY_SECRET

## Files
- `/Volumes/AI/agentmemory/src/viewer/server.ts`

_Importance: 6 · Confidence: 1_
