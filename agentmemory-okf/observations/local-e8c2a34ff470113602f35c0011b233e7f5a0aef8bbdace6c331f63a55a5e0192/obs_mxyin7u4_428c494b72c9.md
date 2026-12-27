---
type: CommandRun
title: Configure Hermes API server settings
description: Enabled API server on 0.0.0.0:8642 via hermes CLI
resource: agentmemory://observation/obs_mxyin7u4_428c494b72c9
tags: ["API server configuration", "hermes CLI config", "gateway auto-restart", "commandrun"]
timestamp: 2026-12-22T09:43:13.516742+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 5
confidence: 1
---
# Summary

A terminal command configured the Hermes agent's API server platform settings, enabling it on all interfaces (0.0.0.0) at port 8642. Each config change was applied immediately by the running gateway, which restarted the api_server. Verification output confirmed all settings persisted correctly in /home/davec/.hermes/config.yaml.

## Facts
- Set platforms.api_server.enabled=true, host=0.0.0.0, port=8642 in /home/davec/.hermes/config.yaml
- Command used hermes binary at /home/davec/.hermes/hermes-agent/.hermes/bin/hermes with HERMES_HOME=/home/davec/.hermes
- Verification confirmed all three settings: true, 0.0.0.0, 8642
- Gateway automatically restarted api_server after each config change
- Command completed successfully with exit_code 0

## Concepts
- API server configuration
- hermes CLI config
- gateway auto-restart

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 5 · Confidence: 1_
