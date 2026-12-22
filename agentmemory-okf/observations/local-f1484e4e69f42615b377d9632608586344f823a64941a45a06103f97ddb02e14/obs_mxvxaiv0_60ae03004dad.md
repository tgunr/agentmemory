---
type: discovery
title: AgentMemory CLI and service configuration inspected
description: Read ~/.hermes/scripts/am.py and ~/.agentmemory/iii-config.yaml via terminal
resource: agentmemory://observation/obs_mxvxaiv0_60ae03004dad
tags: ["AgentMemory CLI", "local AgentMemory service", "Hermes slash commands", "iii-config worker configuration", "bearer token authentication", "discovery"]
timestamp: 2026-12-20T14:09:56.987337+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

The agent read am.py and the AgentMemory config files to understand how Hermes quick_commands integrate with the local AM service. It discovered the CLI subcommand set, HTTP endpoint, secret-loading logic, and worker topology backing the service, which matters for operating or extending the /am slash command integration.

## Facts
- ~/.hermes/scripts/am.py is a stdlib-only Python CLI front-end for the local AgentMemory instance at http://localhost:3111
- am.py exposes subcommands: search, status, remember, recall, grep for wiring Hermes /am slash commands
- Bearer secret is loaded from the last AGENTMEMORY_SECRET= line in ~/.agentmemory/.env, falling back to AGENTMEMORY_SECRET env var
- iii-config.yaml defines workers iii-http (port 3111), iii-state (kv/file_based at /Users/davec/data/agentmemory/data/state_store.db), iii-stream (port 3112), iii-queue, iii-pubsub, iii-cron, iii-observability
- CORS in iii-config allows origins on localhost:3111 and localhost:3113

## Concepts
- AgentMemory CLI
- local AgentMemory service
- Hermes slash commands
- iii-config worker configuration
- bearer token authentication

## Files
- `~/.hermes/scripts/am.py`
- `~/.agentmemory/iii-config.yaml`
- `~/.agentmemory/standalone.json`

_Importance: 4 · Confidence: 1_
