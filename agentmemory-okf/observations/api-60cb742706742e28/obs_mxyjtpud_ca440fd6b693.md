---
type: CommandRun
title: Hermes API server health and port verification
description: Checked ports 8642/3111, config, env, and health endpoint for hermes-agent
resource: agentmemory://observation/obs_mxyjtpud_ca440fd6b693
tags: ["API server health check", "port listening verification", "hermes-agent configuration", "environment variable validation", "commandrun"]
timestamp: 2026-12-22T10:16:16.405100+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 4
confidence: 1
---
# Summary

A terminal command verified the hermes API server is running and healthy on port 8642, while port 3111 serves a separate http process. The configuration confirms api_server is enabled on 0.0.0.0:8642 with multiple provider plugins disabled, and the API_SERVER_KEY environment variable is present. The health check returned status ok for hermes-agent version 1.0.8.

## Facts
- Port 3111 is LISTEN by process "http" pid=2060549 fd=15
- Port 8642 is LISTEN by process "hermes" pid=2976847 fd=205
- /home/davec/.hermes/config.yaml line 782: api_server enabled: true, host: 0.0.0.0, port: 8642
- Disabled plugins include alibaba-coding-plan-provider, alibaba-provider, anthropic-provider, arcee-provider, azure-foundry-provider
- /home/davec/.hermes/.env contains exactly 1 line matching ^API_SERVER_KEY=
- Health endpoint http://127.0.0.1:8642/health returned {"status": "ok", "platform": "hermes-agent", "version": "1.0.8"}
- Command completed in 259ms with exit code 0 and no error

## Concepts
- API server health check
- port listening verification
- hermes-agent configuration
- environment variable validation

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/.env`

_Importance: 4 · Confidence: 1_
