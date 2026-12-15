---
type: Error
title: Web search failed due to rate limiting
description: Search query for Upstart epoxy cure time
resource: agentmemory://observation/obs_mt4ey8p0_27f6e2cb6f05
tags: ["API rate limiting", "HTTP 429 error", "epoxy cure time", "error"]
timestamp: 2026-08-22T13:27:54.752961+00:00
source: agentmemory
session_id: 20260822_082743_7eb156
importance: 2
confidence: 1
---
# Summary

The attempt to find technical specifications for Upstart epoxy failed because of API rate limiting on Brave Search and a configuration issue with the Exa fallback. This prevents retrieval of the required cure time data.

## Facts
- Query: "Upstart" clear table top epoxy technical data sheet cure time
- Error: Brave Search returned HTTP 429 (Too Many Requests)
- Secondary error: Keyless Exa search failed due to unrecognized MCP response shape

## Concepts
- API rate limiting
- HTTP 429 error
- epoxy cure time

_Importance: 2 · Confidence: 1_
