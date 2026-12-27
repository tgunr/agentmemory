---
type: CommandRun
title: Inspect agentmemory compose configuration and worker YAML
description: terminal command listed compose dir and catted worker-compose.yaml
resource: agentmemory://observation/obs_my1cx2cj_396c3bfb96b9
tags: ["Docker Compose", "worker configuration", "environment variables", "OpenAI API", "agentmemory", "YAML configuration", "commandrun"]
timestamp: 2026-12-24T09:26:13.795903+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the agentmemory compose directory and printed worker-compose.yaml, revealing the runtime configuration for three containers under namespace agentmemory-3111. The agentmemory worker loads from /opt/mcp/agentmemory/dist/index.mjs with OpenAI and local embedding configuration, compression, reflection, slots, and graph extraction enabled. The subsequent find command for source files returned no results.

## Facts
- Command: ls /home/davec/data/agentmemory/compose/; cat worker-compose.yaml; find compose-state for *.mjs or dist dirs
- Directory contents: config, worker-compose.lock, worker-compose.yaml
- Namespace: agentmemory-3111; engine url ws://127.0.0.1:49134
- Containers: state (package, v0.22.22), http (package, v0.22.8), agentmemory (path:///opt/mcp/agentmemory)
- Agentmemory worker runs dist/index.mjs via /usr/bin/node, start_after [state, http], startup_timeout 300s
- Environment includes OPENAI_API_KEY (eyJhbG...xBMU), OPENAI_BASE_URL https://api.kilo.ai/api/gateway/v1, AGENTMEMORY_[REDACTED_SECRET]
- Feature flags: AGENTMEMORY_AUTO_COMPRESS, INJECT_CONTEXT, REFLECT, SLOTS, CONSOLIDATION_ENABLED, GRAPH_EXTRACTION_ENABLED, LESSON_DECAY_ENABLED all true
- Ports: engine 49134, REST 3111, viewer 3113; telemetry disabled
- Find command for .mjs files and dist directories returned no results

## Concepts
- Docker Compose
- worker configuration
- environment variables
- OpenAI API
- agentmemory
- YAML configuration

## Files
- `/home/davec/data/agentmemory/compose/worker-compose.yaml`
- `/home/davec/data/agentmemory/compose/`

_Importance: 5 · Confidence: 1_
