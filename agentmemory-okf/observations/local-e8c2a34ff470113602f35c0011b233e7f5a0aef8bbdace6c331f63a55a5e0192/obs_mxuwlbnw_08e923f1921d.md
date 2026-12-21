---
type: CommandRun
title: Probe for api_server config, env keys, and listening ports
description: No api_server settings found; only port 3111 is listening
resource: agentmemory://observation/obs_mxuwlbnw_08e923f1921d
tags: ["port listening check", "configuration inspection", "api_server setup", "environment variables", "Hermes config", "commandrun"]
timestamp: 2026-12-19T21:02:35.084461+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 3
confidence: 1
---
# Summary

A diagnostic shell command checked whether an api_server is configured in the Hermes config and .env files and which ports are listening. Neither the config nor the env file contains api_server entries, and only port 3111 (served by an "http" process, pid 4061084) is bound. This indicates the expected api_server service is not configured or running on 8642/8080.

## Facts
- grep of /home/davec/.hermes/config.yaml for "api_server" (context 8 lines) returned no matches
- grep of /home/davec/.hermes/.env for API_SERVER returned no matches (KEY values were redacted in the command via sed)
- ss -ltnp showed 0.0.0.0:3111 LISTEN with process "http", pid=4061084, fd=15
- No listeners on ports 8642 or 8080
- Command exited with code 0; duration 1516ms

## Concepts
- port listening check
- configuration inspection
- api_server setup
- environment variables
- Hermes config

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/.env`

_Importance: 3 · Confidence: 1_
