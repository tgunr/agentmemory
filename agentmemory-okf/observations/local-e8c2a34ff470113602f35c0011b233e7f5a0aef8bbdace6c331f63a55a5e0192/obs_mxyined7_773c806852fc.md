---
type: CommandRun
title: Hermes agent health and auth check on port 8642
description: Verified hermes process listening, health ok, capabilities 200
resource: agentmemory://observation/obs_mxyined7_773c806852fc
tags: ["health check", "API authentication", "port listening", "hermes agent", "commandrun"]
timestamp: 2026-12-22T09:43:21.979995+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 4
confidence: 1
---
# Summary

A terminal command verified the hermes agent service on port 8642. The process (PID 2976847) is listening, the health check returns ok with version 1.0.8, and the authenticated capabilities endpoint returns 200 OK, confirming the service is healthy and auth middleware is functioning.

## Facts
- hermes process (PID 2976847) listening on 0.0.0.0:8642
- Health endpoint returned status ok, platform hermes-agent, version 1.0.8
- Capabilities endpoint returned HTTP 200 with Authorization Bearer token
- Command completed with exit code 0 in 469ms

## Concepts
- health check
- API authentication
- port listening
- hermes agent

_Importance: 4 · Confidence: 1_
