---
type: CommandRun
title: Inspect Ollama cron jobs and configuration
description: Searching for ollama-related tasks and service definitions
resource: agentmemory://observation/obs_mxnlw0qk_5d93379f57df
tags: ["cron jobs", "ollama router", "system configuration", "hermes configuration", "commandrun"]
timestamp: 2026-12-14T18:28:35.132449+00:00
source: agentmemory
session_id: local-65f89c482243e6c7c46bad709163a2cde24535ed44c383aa4a23243a879b165c
importance: 4
confidence: 1
---
# Summary

The user executed a composite command to audit cron jobs and system configuration for any mentions of 'ollama'. This revealed a GPU price monitor job and service definitions in the Hermes configuration files.

## Facts
- Cron job '2d0179b502d9 GPU price monitor' uses 'gpu_price_monitor.sh' but has no specific ollama model/provider set in jobs.json
- 'config.yaml' contains service definitions for 'ollama-router' and 'ollama-cloud-provider'
- The 'ollama-router' service uses PYTHONPATH: /Users/davec/MCP_Local/mcp-ollama-router/src

## Concepts
- cron jobs
- ollama router
- system configuration
- hermes configuration

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
