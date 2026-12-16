---
type: Error
title: Web extract blocked internal URL
description: Attempted to fetch configuration from localhost
resource: agentmemory://observation/obs_mt4hhdhb_462f4d3f2c9c
tags: ["network security", "SSRF protection", "internal endpoint access", "error"]
timestamp: 2026-08-22T14:38:46.652919+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 3
confidence: 0.9
---
# Summary

The web_extract tool failed to retrieve data from a local endpoint due to security restrictions against accessing private or internal network addresses. This prevents the agent from reading the hermes configuration via this specific tool.

## Facts
- Target URL: http://127.0.0.1:63317/hermes/config
- Error: Blocked: URL targets a private or internal network address

## Concepts
- network security
- SSRF protection
- internal endpoint access

_Importance: 3 · Confidence: 0.9_
