---
type: CommandRun
title: Probe local API endpoints
description: Attempting to fetch version and tags via curl
resource: agentmemory://observation/obs_mwa4vdbm_70c83fa03f34
tags: ["API probing", "connectivity testing", "local service discovery", "commandrun"]
timestamp: 2026-11-10T03:31:28.686867+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 3
confidence: 1
---
# Summary

The attempt to probe the local service at port 11500 failed. Both the version and tags endpoints were unreachable, suggesting the service is either not running or not listening on that interface.

## Facts
- Target URL: http://127.0.0.1:11500/api/version
- Target URL: http://127.0.0.1:11500/api/tags
- The /api/tags probe returned HTTP 000, indicating a connection failure or immediate refusal
- The file /tmp/ptags.json was not created because the curl command failed to execute successfully

## Concepts
- API probing
- connectivity testing
- local service discovery

_Importance: 3 · Confidence: 1_
