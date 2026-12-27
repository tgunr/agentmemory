---
type: CommandRun
title: agentmemory health check returns OK
description: Local curl to http://127.0.0.1:3111/agentmemory/livez
resource: agentmemory://observation/obs_mu73j4qs_9006fb2853ac
tags: ["agentmemory", "health check", "localhost HTTP", "vector size", "commandrun"]
timestamp: 2026-09-18T15:11:14.881800+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 2
confidence: 1
---
# Summary

A local health check against the agentmemory service returned a successful status response. This confirms the service is reachable and running on the expected port, with a viewer available on port 3113.

## Facts
- curl command http://127.0.0.1:3111/agentmemory/livez completed with exit code 0.
- Response JSON: service=agentmemory, status=ok, vector.size=2049, viewerPort=3113, viewerSkipped=false.
- The health endpoint reported the agentmemory service as healthy.

## Concepts
- agentmemory
- health check
- localhost HTTP
- vector size

_Importance: 2 · Confidence: 1_
