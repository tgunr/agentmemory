---
type: CommandRun
title: Hermes-agent health check via terminal
description: Curl health and capabilities endpoints on 10.1.2.1:8642
resource: agentmemory://observation/obs_mxyinj42_6982f13a872d
tags: ["HTTP health check", "API authentication", "hermes-agent", "commandrun"]
timestamp: 2026-12-22T09:43:28.130448+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 4
confidence: 1
---
# Summary

A terminal command checked the hermes-agent service health and capabilities on 10.1.2.1:8642. The service is operational (version 1.0.8) but the capabilities endpoint requires authentication, returning 401 without a key.

## Facts
- Executed curl against http://10.1.2.1:8642/health and /v1/capabilities on user device with 60s timeout
- Health response: status ok, platform hermes-agent, version 1.0.8
- Capabilities endpoint returned HTTP 401 without API key
- Command completed in 485ms with exit code 0 and no error

## Concepts
- HTTP health check
- API authentication
- hermes-agent

_Importance: 4 · Confidence: 1_
