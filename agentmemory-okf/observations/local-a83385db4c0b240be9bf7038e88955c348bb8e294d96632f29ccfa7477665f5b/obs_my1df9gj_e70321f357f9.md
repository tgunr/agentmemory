---
type: CommandRun
title: Health check of agentmemory service and tunnel
description: Diagnostic curl to verify search endpoint responsiveness
resource: agentmemory://observation/obs_my1df9gj_e70321f357f9
tags: ["health check", "agentmemory service", "local API endpoint", "commandrun"]
timestamp: 2026-12-24T09:40:22.819767+00:00
source: agentmemory
session_id: local-a83385db4c0b240be9bf7038e88955c348bb8e294d96632f29ccfa7477665f5b
importance: 2
confidence: 1
---
# Summary

A diagnostic command verified that the local agentmemory service on port 3111 is responding to search requests successfully. The tunnel log tail produced no visible output, and the API returned a well-formed JSON response indicating the search endpoint is operational.

## Facts
- Command tailed /Users/davec/.agentmemory/tunnel.log (no visible output)
- AGENTMEMORY_SECRET found in /Users/davec/.agentmemory/.env (value masked)
- POST to http://127.0.0.1:3111/agentmemory/search returned valid JSON with excluded_by_budget=0 and format=full
- Exit code 0, no errors

## Concepts
- health check
- agentmemory service
- local API endpoint

## Files
- `/Users/davec/.agentmemory/tunnel.log`
- `/Users/davec/.agentmemory/.env`

_Importance: 2 · Confidence: 1_
