---
type: CommandRun
title: Local API health check and images endpoint query
description: Terminal command testing localhost:5002 service
resource: agentmemory://observation/obs_mwza1fo1_c1fa8a100956
tags: ["HTTP health check", "API endpoint error", "localhost service testing", "commandrun"]
timestamp: 2026-11-27T17:50:24.145931+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to verify a local API service running on port 5002. The health check succeeded with status "ok", confirming the service is running, but the /api/images endpoint returned an Internal Server Error when queried with a DXF samples directory path, indicating an endpoint-specific failure.

## Facts
- Health endpoint http://127.0.0.1:5002/health returned {"status":"ok"}
- /api/images?path=/Users/davec/Desktop/DXF/Samples returned Internal Server Error
- Command included sleep 3 before executing curls
- Both curl requests used 10 second timeout (-m 10)
- Command exit code was 0 despite the Internal Server Error response
- Task ID: 20261005_021022_78c10e

## Concepts
- HTTP health check
- API endpoint error
- localhost service testing

## Files
- `/Users/davec/Desktop/DXF/Samples`

_Importance: 4 · Confidence: 1_
