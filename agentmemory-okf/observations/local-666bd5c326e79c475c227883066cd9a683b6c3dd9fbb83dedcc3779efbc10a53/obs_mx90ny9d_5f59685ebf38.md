---
type: CommandRun
title: API endpoint connectivity test via curl
description: Verified GET and POST responses on pve.polymicro.net/apple-all
resource: agentmemory://observation/obs_mx90ny9d_5f59685ebf38
tags: ["HTTP status codes", "REST API endpoint testing", "curl", "authentication enforcement", "commandrun"]
timestamp: 2026-12-04T13:25:40.273266+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 5
confidence: 1
---
# Summary

Ran curl commands to verify API endpoint availability and authentication behavior. The index endpoint is reachable (200 OK), while the add-all endpoint correctly rejects unauthenticated POST requests with a 400 status. This confirms the service is running and authentication is enforced on the write endpoint.

## Facts
- GET https://pve.polymicro.net/apple-all/ returned HTTP 200
- POST https://pve.polymicro.net/apple-all/api/add-all without auth token returned HTTP 400
- Command executed via terminal tool with 120s timeout, completed in 142ms
- Exit code was 0 with no errors

## Concepts
- HTTP status codes
- REST API endpoint testing
- curl
- authentication enforcement

_Importance: 5 · Confidence: 1_
