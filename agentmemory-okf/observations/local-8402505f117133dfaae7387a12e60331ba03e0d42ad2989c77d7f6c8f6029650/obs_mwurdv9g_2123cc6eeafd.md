---
type: CommandRun
title: Health check on agentmemory service
description: GET /agentmemory/health returned 200 after 30s startup wait
resource: agentmemory://observation/obs_mwurdv9g_2123cc6eeafd
tags: ["health check", "service startup verification", "commandrun"]
timestamp: 2026-11-24T13:57:06.820418+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

A 30-second startup wait followed by a health probe to the local agentmemory service returned HTTP 200, confirming the service is up and responsive on port 3111.

## Facts
- Endpoint: http://127.0.0.1:3111/agentmemory/health
- HTTP status code: 200
- Command waited 30 seconds before polling
- Exit code: 0, no error

## Concepts
- health check
- service startup verification

_Importance: 3 · Confidence: 1_
